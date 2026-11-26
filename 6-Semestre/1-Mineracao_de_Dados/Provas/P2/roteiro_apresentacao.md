# Roteiro de Gravação – Prova 2: VAE e Visualização de Dados

> **Ordem das imagens na tela (DINOv3 à esquerda | YOLO à direita):** `1` → `2` → `3` → `4` → `5` → `6` → `comparacao_modelos_resumo.png` (tela cheia).  
> **Tempo total estimado:** ~17 a 19 minutos (dentro do limite de 20 minutos).

---

## 1. Abertura e conjunto de dados (~1,5 min)

**Na tela:** notebook (`prova_2.ipynb`).

- Objetivo: implementar um VAE e comparar seu espaço latente 2D com PCA, t-SNE e UMAP.
- Dados: os mesmos da Prova 1, totalizando **1.010 instâncias** com dois extratores:
  - **DINOv3 Base:** 768 dimensões.
  - **YOLO treinado:** 2.048 dimensões.
- Pré-processamento: `StandardScaler` (média 0, desvio 1), sem valores nulos ou infinitos.
- **6 classes** bastante desbalanceadas: *Distribuido Medio* (664, ~66%), *Denso Medio* (195), *Distribuido Pequeno* (101), *Denso Pequeno* (24), *Denso Grande* (13) e *Distribuido Grande* (13).
- Outros rótulos analisados: **densidade** (Distribuido/Denso), **porte** (Pequeno/Medio/Grande) e **origem** (733 novas, ~73%; 277 OBB, ~27%).
- **Aviso importante:** os gráficos de dispersão mostram as **1.010 imagens**, mas as **métricas quantitativas usam só as 733 novas**, porque elas não participaram do treinamento do YOLO (avaliação mais justa).

---

## 2. Arquitetura e treinamento do VAE (~2,5 min)

**Na tela:** notebook (`prova_2.ipynb`, células da arquitetura e treino).

| Modelo | Encoder | Decoder |
| --- | --- | --- |
| DINOv3 Base | 768 → 256 → 64 → 2 | 2 → 64 → 256 → 768 |
| YOLO Treinado | 2048 → 512 → 128 → 2 | 2 → 128 → 512 → 2048 |

- **Espaço latente 2D:** exigido para visualização direta e iguala a dimensão de PCA, t-SNE e UMAP. Log-variância limitada em [−10, +10] para evitar instabilidade numérica.
- **Arquitetura simétrica (redução ~4× por camada):** profundidade moderada para evitar sobreajuste com 1.010 amostras.
- **Ativação e regularização:** `GELU` nas camadas ocultas (suave, evita neurônios mortos) + `Dropout 10%`. Saídas **lineares** porque os dados padronizados têm valores positivos e negativos sem limite.
- **Reparametrização e perda:** amostragem diferenciável no treino e vetor determinístico de médias (`mu`) na avaliação. Perda = `MSE + beta × KL`.
- **Configuração de treino:** divisão **85% treino / 15% validação** estratificada por classe; otimizador **AdamW** (`lr = 0,001`, `weight_decay = 0,0001`); **batch 64**; **200 épocas**; **KL warmup de 40 épocas** (beta sobe de 0 a 1); melhor checkpoint salvo pela menor perda total de validação com `beta = 1`.

---

## 3. Imagem 1 – Funções de perda e convergência (~2,5 min)

**Na tela:** esquerda `Imagens/dino_base/1-curvas_perda_vae.png` | direita `Imagens/yolo/1-curvas_perda_vae.png`.

### 1. Reconstrução (MSE)
- **Por que a escala é diferente (~400 no DINOv3 vs. ~1.070 no YOLO):** o MSE é somado em todas as dimensões da entrada (768 vs. 2.048), então o valor bruto do YOLO é naturalmente maior.

### 2. Divergência KL Total
- **DINOv3 (esquerda):** sobe até um pico perto de 14,5 nats no começo e depois desce e estabiliza num platô entre 10 e 11 nats. **Por quê:** nas primeiras 40 épocas o *warmup* mantém o peso `beta` baixo, então o encoder espalha os pontos para reconstruir melhor; quando `beta` chega a 1, a regularização puxa o espaço de volta para a normal padrão e equilibra.
- **YOLO (direita):** sobe rápido até ~18 e continua crescendo devagar até ~22 nats. **Por quê:** como o erro de reconstrução em 2.048 dimensões tem magnitude muito maior na soma da perda, o modelo prefere "pagar" uma KL mais alta para guardar mais detalhe em 2D e baixar o MSE.

### 3. Perda Total (Recon + beta*KL)
- **O que acontece:** acompanha a queda da reconstrução e converge de forma suave, sem oscilações bruscas. A linha verde pontilhada (`beta_t`) encosta na azul (`beta=1`) na época 40, quando termina o *warmup*.
- **Linha vermelha tracejada (melhor checkpoint):** **época 166** no DINOv3 e **época 196** no YOLO — ambos convergem bem perto do fim do treino (no YOLO, tão perto da época 200 que ainda haveria pequeno ganho marginal com mais épocas).

### 4. KL por Dimensão Latente
- **O que acontece:** as curvas de `z1` e `z2` (treino e validação) andam juntas e altas nos dois modelos (~5 a 6 nats no DINOv3; ~10 a 11 nats no YOLO).
- **O que isso prova:** **não houve colapso posterior**. Se o modelo tivesse ignorado alguma dimensão, uma das curvas teria caído para perto de zero; aqui o *warmup* funcionou e as duas dimensões trabalham de forma equilibrada.

---

## 4. Imagem 2 – Avaliação quantitativa e estabilidade (~3 min)

**Na tela:** esquerda `Imagens/dino_base/2-comparacao_metricas_quantitativas.png` | direita `Imagens/yolo/2-comparacao_metricas_quantitativas.png`.

**Contexto antes de ler os 3 gráficos:** métricas calculadas nas **733 imagens novas**, sob condições equivalentes (mesma padronização, saída 2D e **5 sementes**, de 42 a 46; os tracinhos pretos nas barras são o desvio padrão dessas 5 execuções).

### 1. Silhouette Score – Novas (Média ± DP)
- **O que acontece nas barras:**
  - **Classe (azul) e Porte (verde)** ficam quase todas **abaixo de zero** nos dois modelos. **Por quê:** há forte sobreposição entre essas categorias em 2D — muitas amostras ficam mais próximas de outra classe do que da própria.
  - **Densidade (laranja)** é a única claramente **positiva** em todos os métodos, e o **VAE** tem a maior barra média nos dois modelos (~0,25 no DINOv3 e ~0,24 no YOLO). **Por quê:** o VAE organiza *Distribuido* e *Denso* em regiões contínuas, sem fragmentar em várias sub-ilhas.
- **O que acontece nas barras de erro (estabilidade):**
  - PCA (determinístico), t-SNE e UMAP têm barras de erro minúsculas (muito estáveis).
  - No **VAE**, as barras de erro são grandes — principalmente no **YOLO** (direita), onde a barra de Classe cruza o zero e a de Densidade cruza a altura do PCA. **Por quê:** cada semente cai em um mínimo local diferente do treino neural, mudando a sobreposição global entre grupos. No DINOv3 a vantagem do VAE sobre o UMAP é consistente; no YOLO a vantagem sobre o PCA é modesta por causa dessa variância.

### 2. Trustworthiness (k=10)
- **O que acontece:** mede se os 10 vizinhos mais próximos em 2D realmente eram vizinhos no espaço original.
  - **DINOv3 (esquerda):** PCA `0,856` | t-SNE `0,964` | UMAP `0,955` | VAE `0,947`.
  - **YOLO (direita):** PCA `0,755` | t-SNE `0,938` | UMAP `0,922` | VAE `0,912`.
- **Por que deu esse resultado:**
  - t-SNE, UMAP e VAE superam muito o PCA porque capturam relações não lineares (t-SNE e UMAP otimizam diretamente vizinhanças locais; o PCA linear perde muita estrutura em 2D).
  - O **DINOv3** é melhor que o **YOLO** em todas as barras porque comprimir **768D → 2D** distorce menos a vizinhança do que comprimir **2.048D → 2D**.
  - As barras de erro são quase invisíveis em todos os métodos — inclusive no VAE — mostrando alta estabilidade na preservação local.

### 3. kNN Bal. Acc. – Novas (k=10, 5-fold)
- **O que acontece:** nos dois modelos aparece o mesmo padrão de 3 degraus — **Densidade (laranja)** alta (~0,56 a 0,70), **Porte (verde)** no meio (~0,34 a 0,42) e **Classe (azul)** baixa (~0,18 a 0,27), com barras de erro pequenas (estáveis).
- **Por que deu esse resultado:**
  - **Densidade** é o padrão visual mais fácil de separar (só 2 grupos bem definidos).
  - **Classe (6 categorias)** fica baixa em todos os métodos — e isso não é culpa da projeção 2D, mas do **desbalanceamento extremo** (66% em uma classe e apenas 2 a 5 imagens novas nas classes *Grande*, onde o kNN erra quase tudo).
  - Entre os 4 métodos, os não lineares (t-SNE, UMAP e VAE) entregam desempenho parecido entre si e sempre acima do PCA.

---

## 5. Gráficos comparativos dos quatro métodos (~4 min)

> **Na tela:** passar na sequência `3` → `4` → `5` → `6` (sempre **DINOv3 à esquerda | YOLO à direita**). Lembrar que todos esses gráficos mostram as **1.010 imagens**.

### Imagem 3 – Por Classe (`3-painel_2x2_classe.png`)
- **PCA:** nuvem espalhada com muita mistura. **Por quê:** é linear e só retém **28,13%** da variância no DINOv3 e **21,93%** no YOLO — mais de 70% da informação fica de fora.
- **t-SNE:** junta melhor *Denso Medio* (laranja) e *Denso Grande* (losango amarelo) em uma região coesa, separados da grande massa de *Distribuido Medio* (azul), mas fragmenta classes raras em pequenos grupos. **Por quê:** prioriza vizinhança local e não preserva distâncias globais.
- **UMAP:** forma ilhas muito compactas e isoladas (3 blocos claros no DINOv3; massa à esquerda + ilha isolada à direita no YOLO). **Por quê:** comprime vizinhos locais (`min_dist=0,1`), o que destaca grupos visualmente mas exagera os vazios entre eles.
- **VAE:** nuvem contínua centrada em `(0, 0)`, sem ilhas isoladas, deslocando as classes densas para um lado e mantendo as raras sobrepostas no centro. **Por quê:** a divergência KL puxa o espaço latente para uma distribuição normal contínua, impedindo a criação de ilhas separadas à força.

### Imagem 4 – Por Densidade (`4-painel_2x2_densidade.png`)
- **O que acontece:** com apenas duas cores (*Distribuido* em azul vs. *Denso* em triângulo vermelho), a separação fica muito mais limpa nos quatro métodos.
- **PCA:** já mostra tendência de separação, mas mistura bastante na fronteira pela limitação linear.
- **t-SNE e UMAP:** concentram os triângulos vermelhos em bolsões bem marcados, mas quebram os pontos azuis em múltiplos grupos.
- **VAE:** cria um gradiente contínuo e bem limpo separando a região azul da vermelha nos dois modelos — é exatamente essa organização contínua sem fragmentação que dá ao VAE o maior Silhouette de Densidade na Imagem 2.

### Imagem 5 – Por Porte (`5-painel_2x2_porte.png`)
- **O que acontece:** os losangos vermelhos (*Grande*, n=26) até se concentram em zonas específicas, mas os triângulos verdes (*Pequeno*, n=125) ficam espalhados dentro e nas bordas da nuvem azul (*Medio*, n=859) em **todos** os quatro métodos (PCA, t-SNE, UMAP e VAE).
- **Por que deu esse resultado:** nos embeddings originais, *Pequeno* e *Medio* não têm separação visual forte o suficiente frente a fatores mais dominantes — por isso nenhuma projeção 2D consegue separá-los e o Silhouette de Porte fica negativo.

### Imagem 6 – Por Origem (`6-painel_2x2_origem.png`)
- **O que acontece:** é a separação mais nítida de todas — os pontos verdes (`novas`, n=733) e os triângulos laranjas (`obb`, n=277) ocupam regiões quase totalmente separadas nos quatro métodos, tanto no **YOLO (direita)** quanto no **DINOv3 (esquerda)**.
- **O que isso revela:** aquelas ilhas separadas que vimos no **UMAP** e no **t-SNE** nas imagens anteriores eram, na verdade, a separação entre os lotes `obb` e `novas`, e não separação pura de classes.
- **Por que isso aconteceu nos dois modelos:** como o DINOv3 Base nunca foi treinado nessas imagens e ainda assim separa verde de laranja com a mesma clareza que o YOLO, existe uma diferença visual real de domínio/coleta entre os dois lotes.

---

## 6. Síntese final – Discussão crítica e conclusões (~3 min)

**Na tela (tela cheia):** `Imagens/comparacao_modelos_resumo.png` (YOLO em vermelho | DINOv3 em verde).

### Quadrante 1 – kNN Bal. Acc. – Classe (Novas)
- **O que acontece:** YOLO (vermelho) fica um pouco acima do DINOv3 (verde) em PCA, UMAP e VAE; t-SNE dá leve vantagem ao DINOv3. Porém, todos ficam baixos (entre `0,18` e `0,27`).
- **Conclusão:** a limitação nas 6 classes vem do **desbalanceamento extremo e das classes raras** nos dados, não da redução para 2D.

### Quadrante 2 – Preservação Local – Trustworthiness (k=10)
- **O que acontece:** DINOv3 (verde) vence o YOLO (vermelho) em todos os 4 métodos, e o PCA fica muito abaixo de t-SNE, UMAP e VAE (todos acima de `0,91`).
- **Conclusão:** métodos **não lineares são indispensáveis** para projetar embeddings profundos em 2D.

### Quadrante 3 – Silhouette Densidade (Novas)
- **O que acontece:** o **VAE** alcança as maiores médias nos dois modelos, mas com barra de erro bem maior no YOLO (vermelho).
- **Conclusão:** grupos visualmente isolados (como as ilhas do UMAP) não garantem uma representação melhor. Cada método tem seu papel: t-SNE maximiza vizinhança local (mas não projeta dados novos), UMAP destaca clusters (mas distorce distâncias globais), e o **VAE** entrega um espaço contínuo, paramétrico e competitivo — com a ressalva da sensibilidade do Silhouette à semente.

### Quadrante 4 – Auditoria de Viés – kNN(origem|classe) Controlado
- **O que acontece:** mesmo controlando dentro de cada classe, todas as barras (Espaço Original, PCA, t-SNE, UMAP e VAE) ficam entre **0,85 e 0,95**, muito acima da linha pontilhada de **0,50 (acaso)** — e as barras verdes do **DINOv3** são iguais ou **maiores** que as vermelhas do **YOLO**.
- **Conclusão:** a separação entre `obb` e `novas` não é apenas sobreajuste do YOLO ao treino OBB; ela já está presente nas características visuais dos dois lotes. Isso confirma que foi essencial avaliar as métricas principais no subconjunto de imagens novas.

**Fechamento:** todo o código, gráficos, métricas e checkpoints treinados estão salvos e reprodutíveis no notebook. Agradecer e encerrar.

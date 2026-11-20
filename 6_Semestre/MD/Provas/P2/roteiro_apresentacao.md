# Roteiro de Leitura (Até 20 minutos) – Prova 2: VAE e Visualização de Dados

> **Como usar:** Este roteiro está escrito em formato de **fala direta** para você ler durante a gravação, guiado pelas imagens em `Imagens/`.  
> **Padrão de tela (a partir da Seção 3):** sempre **2 imagens lado a lado** — **Esquerda: DINOv3 Base** | **Direita: YOLO Treinado** (e a imagem consolidada em tela cheia no encerramento).  
> **Tempo total estimado:** ~18 a 19 minutos (dentro do limite de 20 minutos).

---

## 1. Abertura e Conjunto de Dados (~2 min)
**Na tela:** Título do notebook (`prova_2.ipynb`) ou Seção 1 de `Imagens/resumo_para_analise.md`.

> "Olá! Neste trabalho, o objetivo foi implementar e treinar um Autoencoder Variacional, o VAE, e comparar as representações em duas dimensões geradas por ele com três métodos clássicos de redução de dimensionalidade: PCA, t-SNE e UMAP.
>
> Nós avaliamos dois extratores de características diferentes sobre o mesmo conjunto de imagens, com um total de **1.010 instâncias**, atendendo ao mínimo de mil amostras exigido.
>
> O primeiro extrator é um **YOLO treinado**, que gera vetores de **2.048 dimensões**. O segundo é o **DINOv3 Base**, que gera vetores de **768 dimensões**.
>
> Como pré-processamento, aplicamos o `StandardScaler` para padronizar todas as variáveis com média zero e desvio padrão um, garantindo que não houvesse valores nulos ou infinitos.
>
> Os dados estão divididos em **6 classes**, com um desbalanceamento bem forte: a classe *Distribuido Medio* representa quase 66% do conjunto (664 imagens), seguida por *Denso Medio* (195) e *Distribuido Pequeno* (101). Já as classes menores — *Denso Pequeno* (24), *Denso Grande* (13) e *Distribuido Grande* (13) — têm bem poucas amostras. Além das classes, também analisamos os rótulos por **densidade** (Distribuído ou Denso), por **porte** (Pequeno, Médio ou Grande) e pela **origem** das imagens: **733 imagens novas** (cerca de 73%) e **277 imagens do conjunto OBB** (cerca de 27%). O foco principal da nossa avaliação é no subconjunto de imagens novas, porque elas não participaram do treinamento do YOLO."

---

## 2. Arquitetura e Configurações de Treinamento do VAE (~3 min)
**Na tela:** Célula 2 e Célula 3 do notebook (`EmbeddingVAE` e `treinar_vae`).

> "Agora falando sobre a arquitetura e o treinamento do VAE.
>
> O espaço latente foi configurado com **2 dimensões**, para permitir a visualização direta em gráficos de dispersão e manter igualdade dimensional com o PCA, o t-SNE e o UMAP. Também limitamos a log-variância entre menos 10 e mais 10 para evitar instabilidades numéricas.
>
> Construímos uma arquitetura simétrica com redução aproximada de quatro vezes por camada:
> - No **YOLO**, o encoder vai de **2.048 → 512 → 128 → 2** dimensões no espaço latente, e o decoder faz o caminho inverso: **2 → 128 → 512 → 2.048**.
> - No **DINOv3 Base**, o encoder vai de **768 → 256 → 64 → 2**, e o decoder espelha: **2 → 64 → 256 → 768**.
>
> Essa proporção dá capacidade não linear suficiente para cada modelo sem exagerar no número de parâmetros para 1.010 amostras.
>
> Nas camadas ocultas, usamos a função de ativação **GELU**, que tem derivada suave e evita neurônios mortos, junto com **Dropout de 10%** para regularização. Já nas saídas de média, log-variância e reconstrução final, usamos camadas **lineares**, porque os dados padronizados assumem valores positivos e negativos sem limite fixo.
>
> Durante o treinamento, aplicamos o truque de reparametrização para permitir a passagem dos gradientes na amostragem. Já na etapa de avaliação e visualização, usamos diretamente o vetor determinístico de médias gerado pelo encoder.
>
> Sobre as configurações de treino: dividimos os dados de forma estratificada em **85% para treino e 15% para validação**. Usamos o otimizador **AdamW** com taxa de aprendizado de **0,001**, *weight decay* de **0,0001**, *batch size* de **64** e **200 épocas**. Além disso, aplicamos um *warmup* de **40 épocas** na divergência KL, onde o peso beta sobe linearmente de zero até um. Isso evita que o modelo ignore o espaço latente no começo do treino. Ao final, salvamos o melhor modelo com base na menor perda total de validação com beta igual a um."

---

## 3. Comportamento das Funções de Perda (~2 min 30 s)

**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/curvas_perda_vae.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/curvas_perda_vae.png`

**O que está acontecendo nas imagens (para apontar com o mouse):**
- **Quadrantes 1 e 3 (Reconstrução e Perda Total):** as curvas azul (treino) e laranja (validação) despencam nas primeiras 25 épocas e estabilizam. Na esquerda (DINOv3), azul e laranja andam quase juntas; na direita (YOLO), há um afastamento estável entre treino e validação por causa da dimensão bem maior (2048D).
- **Quadrantes 2 e 4 (KL Total e KL por Dimensão):** na esquerda (DINOv3), a KL faz um pico inicial perto de 14,5 durante o *warmup* e depois estabiliza num platô em torno de 11 nats. Na direita (YOLO), sobe rápido até 18 e cresce devagar até 22 nats. Em ambos, as curvas de `z1` e `z2` caminham juntas — provando que nenhuma dimensão "morreu".
- **Linha tracejada vermelha:** marca a época do melhor checkpoint (**166** na esquerda, **196** na direita).

### Fala guiada
> "Aqui na tela temos as curvas de evolução das perdas do VAE: à esquerda o **DINOv3 Base** e à direita o **YOLO Treinado**. A perda total soma o erro de reconstrução (MSE) com a divergência KL ponderada por beta.
>
> Olhando os gráficos de **reconstrução** e **perda total**, nos dois modelos vemos uma queda muito rápida nas primeiras 25 épocas, seguida de uma descida suave até estabilizar.
> - Na imagem da **esquerda (DINOv3 Base, 768 dimensões)**, a perda de validação cai de cerca de 630 para 400, e as curvas de treino e validação ficam bem próximas, mostrando pouco sobreajuste.
> - Na imagem da **direita (YOLO, 2048 dimensões)**, o erro de validação cai de cerca de 1.725 para perto de 1.070. Aqui vemos uma distância estável entre treino (azul) e validação (laranja), o que é esperado porque a entrada tem 2.048 dimensões para mil amostras.
>
> Agora olhando os gráficos de **divergência KL** (total e por dimensão): o ponto mais importante é que **não houve colapso posterior**. Nos dois lados, as curvas das dimensões z1 e z2 permanecem ativas e equilibradas do início ao fim.
> - No **DINOv3 (esquerda)**, a KL atinge um pico perto de 14,5 nats durante o *warmup*, cai conforme beta chega a 1 na época 40, e estabiliza em um platô de **11,15 nats** (5,8 em z1 e 5,4 em z2).
> - No **YOLO (direita)**, a KL sobe rápido até 18 e cresce gradualmente até **22,06 nats** (10,8 em z1 e 11,3 em z2).
>
> Por fim, comparando a reconstrução em 2D contra o PCA linear, o VAE foi muito superior: no YOLO, o VAE atingiu um R² de **0,58** contra **0,22** do PCA; e no DINOv3 Base, **0,53** contra **0,28** do PCA."

---

## 4. Convergência e Estabilidade do Treinamento (~2 min 30 s)

**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/comparacao_metricas_quantitativas.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/comparacao_metricas_quantitativas.png`

**O que está acontecendo nas imagens (para apontar com o mouse):**
- Olhe para os **tracinhos pretos no topo das barras** (eles representam o desvio padrão entre as 5 sementes).
- Nos gráficos do **meio (Trustworthiness)** e da **direita (kNN)**, os tracinhos pretos são bem pequenos em todos os métodos — inclusive no VAE — mostrando estabilidade.
- Já no gráfico da **esquerda (Silhouette)**, o PCA, t-SNE e UMAP têm tracinhos minúsculos, mas no **VAE** — principalmente na imagem da direita (YOLO) — as barras de erro de Classe (azul) e Porte (verde) são enormes, ilustrando visualmente a sensibilidade do Silhouette à inicialização.

### Fala guiada
> "Sobre a convergência e a estabilidade do treinamento: como vimos nas linhas tracejadas vermelhas dos gráficos anteriores, os dois modelos convergiram de forma limpa, sem explosão de perda. Os melhores checkpoints foram salvos na fase final do treino: **época 166** no DINOv3 Base e **época 196** no YOLO. Também validamos que os arquivos `.pt` recarregam exatamente as mesmas coordenadas.
>
> Para testar a estabilidade, rodamos o experimento com **5 sementes aleatórias** (de 42 a 46). Aqui na tela — DINOv3 à esquerda e YOLO à direita — as barras pretas verticais mostram o desvio padrão dessas 5 execuções:
> - O **PCA** é determinístico, então não varia entre sementes.
> - O **t-SNE** e o **UMAP** têm barras de erro bem pequenas, mostrando alta estabilidade em todas as métricas.
> - O **VAE** também é muito estável no **Trustworthiness** (desvio padrão menor que 0,003 nos dois modelos) e na acurácia do **kNN** (desvio padrão em torno de 0,01).
> - Porém, olhem o gráfico de **Silhouette** à esquerda de cada imagem, especialmente no **YOLO**: as barras de erro do VAE para Classe e Porte são muito grandes (no YOLO, Silhouette de classe ficou em menos 0,10 com desvio padrão de 0,14). Isso acontece porque o espaço latente do VAE pode rotacionar ou mudar de escala relativa dependendo da semente, o que afeta métricas baseadas em distâncias globais como o Silhouette.
>
> Além disso, fizemos um teste suplementar no DINOv3 variando o peso **beta** em 1, 10 e 100. Aumentar o beta derrubou a KL de 11,15 para 4,87 e 1,10, mas piorou a separação no kNN quando beta chegou a 100 — confirmando que **beta igual a 1** entrega o melhor equilíbrio."

---

## 5. Gráficos Comparativos dos Quatro Métodos (~3 min 30 s)

> **Dica de gravação:** Aqui você vai trocar os pares de imagens rapidamente (DINOv3 sempre à esquerda, YOLO sempre à direita), passando por **Classe**, **Densidade**, **Porte** e **Origem**.

### 5A. Visão por Classe (6 categorias)
**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/painel_2x2_classe.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/painel_2x2_classe.png`

**O que está acontecendo nas imagens:**
- **PCA (superior esquerdo):** nuvem espalhada; os pontos laranjas (*Denso Medio*) e losangos amarelos (*Denso Grande*) ficam na parte inferior no DINOv3 e no canto inferior esquerdo no YOLO, mas com muita mistura.
- **t-SNE (superior direito):** separa melhor a região de *Denso Medio* + *Denso Grande* (embaixo) da nuvem azul (*Distribuido Medio*), mas fragmenta grupos.
- **UMAP (inferior esquerdo):** cria ilhas muito compactas e isoladas (3 blocos claros no DINOv3; 2 grandes blocos e uma ilha à direita no YOLO).
- **VAE (inferior direito):** nuvem mais arredondada e contínua centrada na origem, sem ilhas desconectadas, mas empurrando *Denso* para uma direção.

### Fala guiada (5A)
> "Agora vamos comparar visualmente os quatro métodos nos gráficos de dispersão, sempre com o **DINOv3 à esquerda** e o **YOLO à direita**.
>
> Começando pelas **6 classes**:
> - No **PCA**, vemos uma nuvem contínua e bem espalhada. Por ser linear, ele captura apenas **28,1%** da variância no DINOv3 e **21,9%** no YOLO, misturando bastante as classes menores.
> - No **t-SNE**, a vizinhança local melhora bastante: os pontos laranjas (*Denso Medio*) e os losangos amarelos (*Denso Grande*) ficam agrupados em uma região mais coesa, separados da maioria dos pontos azuis (*Distribuido Medio*), embora alguns subgrupos se fragmentem.
> - No **UMAP**, aparecem ilhas muito compactas e visualmente separadas — principalmente no DINOv3, com três blocos bem isolados. Mas vale lembrar que o UMAP exagera os vazios entre grupos e não preserva distâncias globais.
> - Já no **VAE**, temos uma nuvem contínua centrada na origem por causa da regularização gaussiana da KL. Ele não cria ilhas artificiais isoladas, mas empurra as amostras densas para um lado, enquanto as classes raras ficam mais sobrepostas no centro."

---

### 5B. Visão por Densidade (`Distribuido` vs. `Denso`)
**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/painel_2x2_densidade.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/painel_2x2_densidade.png`

**O que está acontecendo nas imagens:**
- Com apenas duas cores (azul = *Distribuido*, triângulo vermelho = *Denso*), o padrão fica muito mais claro. No **VAE** (canto inferior direito de cada imagem), os triângulos vermelhos se concentram no quadrante inferior esquerdo no DINOv3 e no superior direito no YOLO, formando um gradiente limpo em relação à nuvem azul.

### Fala guiada (5B)
> "Trocando agora para a coloração por **densidade** — azul para *Distribuido* e triângulo vermelho para *Denso* — a estrutura fica muito mais evidente. Nos quatro métodos, especialmente no **VAE** no canto inferior direito das duas imagens, vemos um gradiente bem claro separando os triângulos vermelhos da nuvem azul."

---

### 5C. Visão por Porte (`Medio`, `Pequeno`, `Grande`)
**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/painel_2x2_porte.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/painel_2x2_porte.png`

**O que está acontecendo nas imagens:**
- Os losangos vermelhos (*Grande*, apenas 26 amostras) até se agrupam em zonas específicas, mas os triângulos verdes (*Pequeno*, 125 amostras) ficam espalhados e sobrepostos aos pontos azuis (*Medio*, 859 amostras) em praticamente todas as projeções.

### Fala guiada (5C)
> "Já quando colorimos por **porte**, vemos por que essa separação é mais difícil: os losangos vermelhos (*Grande*) até tendem a ficar em regiões específicas, mas os triângulos verdes (*Pequeno*) ficam muito misturados dentro da nuvem azul (*Médio*) em todos os métodos."

---

### 5D. Visão por Origem (`novas` vs. `obb` – Auditoria de Viés)
**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/painel_2x2_origem.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/painel_2x2_origem.png`

**O que está acontecendo nas imagens:**
- É a separação visual mais forte de todo o experimento! Os triângulos laranjas (`obb`, n=277) e os pontos verdes (`novas`, n=733) ocupam regiões quase completamente distintas em **todos os 4 métodos** — e isso acontece tanto no **YOLO (direita)** quanto no **DINOv3 Base (esquerda)**!

### Fala guiada (5D)
> "E agora o resultado visual mais chamativo de todos: colorindo pela **origem** das imagens — verde para **novas** e laranja para **obb**. Olhem como tanto no **YOLO à direita** quanto no **DINOv3 Base à esquerda**, os triângulos laranjas se separam quase completamente dos pontos verdes em todos os quatro métodos, especialmente no UMAP e no t-SNE. Isso mostra um forte viés de domínio entre os dois lotes de imagens."

---

## 6. Avaliação Quantitativa (~3 min)

**Imagens na tela:**
- **Esquerda (DINOv3 Base):** `Imagens/dino_base/comparacao_metricas_quantitativas.png`
- **Direita (YOLO Treinado):** `Imagens/yolo/comparacao_metricas_quantitativas.png`

**O que está acontecendo nas imagens (para apontar com o mouse):**
- **Gráfico do meio (Trustworthiness):** todas as barras do DINOv3 (esquerda: `0,856 / 0,964 / 0,955 / 0,947`) são mais altas que as do YOLO (direita: `0,755 / 0,938 / 0,922 / 0,912`). Em ambos, t-SNE, UMAP e VAE ficam acima de 0,91 e o PCA cai bastante.
- **Gráfico da direita (kNN Bal. Acc.):** a barra laranja (Densidade) chega perto de 0,65–0,70; a verde (Porte) fica perto de 0,34–0,42; e a azul (Classe) fica baixa, entre 0,18 e 0,27.
- **Gráfico da esquerda (Silhouette):** apenas a barra laranja (Densidade) fica claramente positiva em todos os métodos, com o **VAE** vencendo nos dois lados (`0,248` no DINOv3 e `0,242` no YOLO).

### Fala guiada
> "Voltando agora para os gráficos de **métricas quantitativas** nas imagens novas — DINOv3 à esquerda e YOLO à direita — avaliados sob condições equivalentes:
>
> Primeiro, no gráfico do meio, o **Trustworthiness** (com 10 vizinhos), que mede a preservação da vizinhança local:
> - Os três métodos não lineares superam com folga o PCA. O **t-SNE** lidera (**0,964** no DINOv3 e **0,938** no YOLO), seguido de perto pelo **UMAP** (**0,955** e **0,922**) e pelo **VAE** (**0,947** e **0,912**). Já o **PCA** cai para **0,856** e **0,755**.
> - Comparando esquerda e direita, o **DINOv3 Base** preserva melhor a vizinhança local que o YOLO em todos os métodos.
>
> Segundo, no gráfico da direita, a **acurácia balanceada do kNN** (com k=10 em validação cruzada de 5 folds):
> - Para as **6 classes** (barras azuis), os valores ficam entre **0,18 e 0,27**, bem próximos do espaço original (**0,227** no DINOv3 e **0,264** no YOLO). Olhando o *recall* por classe na tabela, vemos o motivo: a classe majoritária *Distribuido Medio* passa de **93%** de acerto, enquanto *Denso Grande* (com só 2 imagens novas) e *Distribuido Grande* (com 5 imagens novas) têm **zero** de recall tanto no espaço original quanto no VAE.
> - Já para **densidade** (barras laranjas), a separação sobe bastante, chegando a **0,70** no t-SNE e no espaço original do YOLO, e **0,65** no VAE. Testando também com k=5 vizinhos, o ranking se mantém igual.
>
> Terceiro, no gráfico da esquerda, o **Silhouette Score**:
> - Para 6 classes (azul) e para porte (verde), quase tudo fica negativo por causa da sobreposição.
> - Mas para **densidade** (laranja), todos ficam positivos, e o **VAE** conquista as maiores médias nos dois modelos: **0,248** no DINOv3 e **0,242** no YOLO, superando t-SNE, UMAP e PCA."

---

## 7. Discussão Crítica e Principais Conclusões (~3 min)

**Imagem na tela (tela cheia):**
- `Imagens/comparacao_modelos_resumo.png`

**O que está acontecendo na imagem (4 quadrantes comparando DINOv3 em verde vs. YOLO em vermelho):**
- **Quadrante 1 (kNN Classe):** YOLO (vermelho) um pouco acima do DINOv3 (verde) em PCA, UMAP e VAE; t-SNE dá leve vantagem ao DINOv3.
- **Quadrante 2 (Trustworthiness):** DINOv3 (verde) vence o YOLO (vermelho) em todos os 4 métodos; PCA fica muito abaixo dos métodos não lineares.
- **Quadrante 3 (Silhouette Densidade):** VAE tem as barras mais altas nos dois modelos.
- **Quadrante 4 (Auditoria de Viés – kNN origem controlado por classe):** todas as barras ficam entre **0,85 e 0,95**, muito acima da linha tracejada de **0,50** (acaso) — e as barras verdes do **DINOv3** são até mais altas que as vermelhas do **YOLO**!

### Fala guiada
> "Para encerrar, deixo na tela este painel consolidado comparando diretamente o **YOLO Treinado (em vermelho)** contra o **DINOv3 Base (em verde)**, e destaco quatro conclusões críticas:
>
> **Primeira:** Métodos não lineares são indispensáveis para visualizar *embeddings* profundos. Como vemos no quadrante 2, o PCA linear perde muita estrutura local em 2D, enquanto t-SNE, UMAP e VAE preservam acima de 91% da vizinhança — e o VAE ainda consegue reconstruir mais que o dobro da variância do PCA.
>
> **Segunda:** Grupos visualmente separados não significam automaticamente uma representação melhor. O UMAP gera ilhas muito nítidas, mas distorce distâncias globais. O t-SNE lidera na preservação local, mas não tem função paramétrica para projetar novos dados. O **VAE**, por outro lado, oferece um espaço latente contínuo, probabilístico e paramétrico, vencendo no Silhouette de densidade (quadrante 3) e mantendo um kNN próximo ao do espaço original — tendo como principal limitação a sensibilidade do Silhouette à semente aleatória.
>
> **Terceira:** O desempenho moderado nas 6 classes (quadrante 1) não é culpa da redução para 2D, mas sim do desbalanceamento extremo do conjunto de dados e da escassez de amostras nas classes raras.
>
> **Quarta e última conclusão:** Olhando o **quadrante 4 (Auditoria de Viés controlada por classe)**, todas as barras ficam entre **0,85 e 0,95**, muito acima da linha de acaso em 0,50. E o achado mais importante: as barras verdes do **DINOv3 Base** — que nunca foi treinado nas nossas imagens — são até mais altas que as vermelhas do **YOLO** (0,94 contra 0,90 no espaço original). Isso prova que a separação entre `obb` e `novas` vem das **características visuais intrínsecas dos lotes de origem**, e não apenas de sobreajuste do YOLO, validando a nossa decisão de focar a avaliação nas imagens novas.
>
> Com isso, encerramos a apresentação. Todo o código, métricas e modelos treinados estão salvos e reprodutíveis no notebook. Muito obrigado!"

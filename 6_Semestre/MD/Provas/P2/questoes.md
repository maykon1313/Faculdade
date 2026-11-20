# Trabalho Prático – Autoencoder Variacional (VAE) e Visualização de Dados

> Documento consolidado respondendo a todas as etapas e questões de [prova_2.md](prova_2.md), baseado exclusivamente nos resultados gerados em `resultados/` (`YOLO Treinado 2048D` e `DINOv3 Base 768D`).

---

## 1. Conjunto de Dados e Pré-processamento

- **Total de instâncias:** $N = 1010$ imagens (atendendo ao requisito mínimo de 1.000 instâncias), divididas em `origem="novas"` ($n = 733$; `72,57%`) e `origem="obb"` ($n = 277$; `27,43%`) (`resultados/resumo_para_analise.md`, Seção 1).
- **Representações vetoriais (*embeddings*):**
  - **YOLO Treinado (`2048D`):** extraído via *tiling* 640×640 com *fallback* e TTA diedral 8× (`features_yolo.parquet`).
  - **DINOv3 Base (`768D`):** ViT-B/16 pré-treinado congelado, extraído com *crop* válido, *letterbox* 640×640 e TTA diedral 8× (`features_dino_base.parquet`).
- **Pré-processamento:** padronização z-score (`StandardScaler`, média 0 e desvio-padrão 1 por dimensão) aplicada separadamente a cada extrator, justificada para igualar a escala das dimensões antes do cálculo de distâncias euclidianas (PCA, t-SNE, UMAP, Silhouette, Trustworthiness e kNN) e estabilizar a perda MSE de reconstrução do VAE.

### Distribuição de Classes e Origens (`resultados/crosstab_classe_origem.csv`)

| Classe | `novas` | `obb` | Total (`All`) | % (`All`) |
| --- | ---: | ---: | ---: | ---: |
| Distribuido Medio | 540 | 124 | 664 | 65,74% |
| Denso Medio | 99 | 96 | 195 | 19,31% |
| Distribuido Pequeno | 69 | 32 | 101 | 10,00% |
| Denso Pequeno | 18 | 6 | 24 | 2,38% |
| Denso Grande | 2 | 11 | 13 | 1,29% |
| Distribuido Grande | 5 | 8 | 13 | 1,29% |
| **Total** | **733** | **277** | **1010** | **100,00%** |

---

## 2. Etapa 1 – Arquitetura, Treinamento e Diagnóstico do VAE

### Escolhas de Arquitetura e Treinamento (`resultados/config.json`)

| Componente | Configuração | Justificativa |
| --- | --- | --- |
| **Dimensionalidade latente** | `latent_dim = 2`, `logvar ∈ [-10, 10]` | Visualização 2D direta em igualdade com PCA, t-SNE e UMAP. |
| **Número de camadas** | Encoder/Decoder simétricos com 2 camadas ocultas (`2048→512→128→2` no YOLO; `768→256→64→2` no DINOv3 Base) | Compressão progressiva (~4× por camada) proporcional à dimensão de entrada, evitando excesso de parâmetros para $N = 1010$. |
| **Funções de ativação** | `GELU` nas camadas ocultas; linear em $\boldsymbol{\mu}$, $\log\boldsymbol{\sigma}^2$ e saída | Derivada suave sem neurônios mortos; saída linear irrestrita compatível com *features* padronizadas (valores positivos e negativos). |
| **Reparametrização** | $\mathbf{z} = \boldsymbol{\mu} + \boldsymbol{\varepsilon}\odot\exp(0{,}5\log\boldsymbol{\sigma}^2)$, $\boldsymbol{\varepsilon}\sim\mathcal{N}(\mathbf{0},\mathbf{I}_2)$ no treino; $\mathbf{z}=\boldsymbol{\mu}$ em avaliação | Permite retropropagação diferenciável através da amostragem estocástica e fornece representação determinística ($\boldsymbol{\mu}$) na inferência. |
| **Função de perda** | $\mathcal{L} = \text{MSE}_{\text{soma}} + \beta \cdot D_{\text{KL}}(q(\mathbf{z}\mid\mathbf{x}) \,\|\, \mathcal{N}(\mathbf{0},\mathbf{I}_2))$ com $\beta = 1{,}0$ e *KL warmup* linear em `40` épocas | Combina fidelidade de reconstrução e regularização latente; o *warmup* reduz risco de colapso posterior no início do treino. |
| **Otimizador e LR** | `AdamW` (`lr = 1e-3`, `weight_decay = 1e-4`), `Dropout(0.10)`, `batch_size = 64` | Convergência estável com regularização de pesos e *dropout* para mitigar *overfitting*. |
| **Épocas e seleção** | `200` épocas; 15% estratificados para validação; melhor *checkpoint* pela menor `val_total_beta1` | Garante seleção objetiva do modelo sem depender da última época. |

### Evolução das Perdas, Convergência e Reconstrução (`resultados/diagnostico_vae_resumo.csv`)

| Modelo | Dim | Melhor Época | Val Loss ($\beta=1$) | MSE/dim (VAE) | $R^2$ (VAE) | MSE/dim (PCA-2) | $R^2$ (PCA-2) | KL Total | KL($z_1$) | KL($z_2$) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **YOLO Treinado** | 2048 | 196 | 1075,2657 | 0,4183 | 0,5817 | 0,7807 | 0,2193 | 22,0646 | 10,7594 | 11,3051 |
| **DINOv3 Base** | 768 | 166 | 406,4844 | 0,4677 | 0,5323 | 0,7187 | 0,2813 | 11,1455 | 5,7752 | 5,3703 |

- **Comportamento das perdas (`yolo/curvas_perda_vae.png`, `dino_base/curvas_perda_vae.png`):** em ambos os modelos, a reconstrução cai rapidamente nas primeiras ~25 épocas e estabiliza gradualmente. No **DINOv3 Base**, a KL atinge pico inicial (~14 nats) durante o *warmup* e estabiliza em ~10–11 nats até a época 200 (melhor época `166`). No **YOLO Treinado**, há *gap* persistente de ~150 unidades entre `train_recon` (~910) e `val_recon` (~1053–1075), e a KL continua em leve elevação até a época 200 (melhor época `196`), indicando *overfitting* moderado de reconstrução.
- **Sensibilidade suplementar a $\beta$ (`resultados/suplementar_beta_vae.csv`, DINOv3 Base, seed 42):**

| $\beta$ | Silhouette Classe (Novas) | Silhouette Classe (All) | kNN Bal. Acc. Classe (Novas) | kNN Bal. Acc. Classe (All) | KL Total | KL($z_1$) | KL($z_2$) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1,0 | -0,1724 | -0,1666 | 0,2184 | 0,3261 | 11,1455 | 5,7752 | 5,3703 |
| 10,0 | -0,1943 | -0,1729 | 0,2206 | 0,3295 | 4,8724 | 2,4559 | 2,4164 |
| 100,0 | -0,1451 | -0,1975 | 0,1918 | 0,3081 | 1,0997 | 0,4583 | 0,6413 |

---

## 3. Etapas 2 e 4 – Métodos 2D, Justificativa das Métricas e Condições Equivalentes

### Configurações Registradas (`resultados/config.json`)

- **Semente principal:** `42` (figuras e *checkpoints*). **Sementes de robustez (5):** `[42, 43, 44, 45, 46]`.
- **PCA:** `n_components=2`, `svd_solver="full"` (determinístico).
- **t-SNE:** `n_components=2`, `perplexity=30`, `init="pca"`, `learning_rate="auto"`.
- **UMAP:** `n_components=2`, `n_neighbors=15`, `min_dist=0.1`, `metric="euclidean"`.
- **VAE:** projeção determinística pelos vetores de média $\boldsymbol{\mu}$ do *encoder*.

### Justificativa das Métricas e Condições Equivalentes

- **Silhouette Score:** avalia coesão intra-classe e separação inter-classes (exigido pelo enunciado).
- **Trustworthiness ($k=10$):** mede preservação de vizinhança local entre o espaço original padronizado e o espaço 2D.
- **kNN Balanced Accuracy ($k=10$ principal, $k=5$ sensibilidade, 5-fold CV estratificado):** avalia utilidade semântica local sob forte desbalanceamento, complementada pelo recall por classe.
- **Auditoria de viés por origem (`Sil.(origem)`, `kNN(origem)` bruta e `kNN(origem|classe)` controlada):** mede a separabilidade entre `obb` e `novas` controlando pela composição de classes.
- **Condições equivalentes:** mesmos dados padronizados, mesmos rótulos, mesma filtragem (`Novas` e `All`), mesmas 5 sementes e mesmo avaliador kNN/CV.
- **Ressalvas:** (i) PCA, t-SNE e UMAP são ajustados sobre todas as 1010 amostras, enquanto o VAE usa 15% para validação/seleção de *checkpoint*; (ii) o Silhouette no espaço original (`768D`/`2048D`) não é diretamente comparável aos valores 2D devido à concentração de distâncias em alta dimensão.

---

## 4. Etapa 3 – Respostas às 5 Questões de Análise

> As métricas no subconjunto `origem="novas"` ($n = 733$, livre de eventual exposição no treino OBB do YOLO) são usadas como foco principal; `All` ($N = 1010$) é reportado como complemento.

### Q1. Os métodos produziram agrupamentos visualmente identificáveis?

- **Medido:** Sim, porém os agrupamentos mais nítidos nos painéis 2×2 (`yolo/painel_2x2_origem.png`, `dino_base/painel_2x2_origem.png`) correspondem primeiramente à **origem das imagens (`obb` vs. `novas`)**, e não às 6 classes semânticas. Em **UMAP** e **t-SNE**, formam-se ilhas bem delimitadas dominadas por `obb` ($n = 277$), refletidas em `resultados/verificacao_vies_origem.csv`: `kNN(origem|classe)` atinge `0,9319` (UMAP) e `0,9305` (t-SNE) no YOLO, e `0,9463` (UMAP) e `0,9397` (t-SNE) no DINOv3 Base; `Sil.(origem)` chega a `0,4583` (YOLO UMAP) e `0,3989` (DINOv3 Base UMAP).
- Nas variáveis semânticas, observa-se partição parcial em **densidade** (`painel_2x2_densidade.png`), com `Silhouette Densidade (Novas)` positivo em todos os métodos (`0,1478` a `0,2420` no YOLO; `0,0943` a `0,2480` no DINOv3 Base; `resultados/resumo_para_analise.md`, Seção 4). Para **classe (6)** e **porte (3)**, predomina forte sobreposição visual (`painel_2x2_classe.png`, `painel_2x2_porte.png`).

### Q2. Quando existem rótulos, as amostras da mesma classe ficaram próximas? Houve separação entre classes distintas?

- **Medido (desbalanceamento):** `Distribuido Medio` concentra `65,74%` (`540/733` em `novas`), enquanto `Denso Grande` (`n = 2` em `novas`) e `Distribuido Grande` (`n = 5` em `novas`) são extremamente raras (`resultados/crosstab_classe_origem.csv`).
- **Medido em `Novas` (`resultados/resumo_para_analise.md`, Seções 4 e 9):**
  - **Classe (6 categorias):** `Silhouette Classe (Novas)` é **negativo em todos os métodos 2D** — YOLO: PCA `-0,1685`, t-SNE `-0,2104 ± 0,0010`, UMAP `-0,2567 ± 0,0168`, VAE `-0,0995 ± 0,1449`; DINOv3 Base: PCA `-0,1644`, t-SNE `-0,1328 ± 0,0011`, UMAP `-0,2087 ± 0,0081`, VAE `-0,1604 ± 0,0640`. A `kNN Bal. Acc. Classe (Novas)` (`k=10`) varia de `0,1820` (DINOv3 Base PCA) a `0,2717 ± 0,0116` (YOLO UMAP), pouco acima do acaso (`0,1667`). Em `recall_por_classe.csv`, `Distribuido Medio` tem recall entre `0,9352` e `0,9630`, enquanto `Denso Grande (n=2)` e `Distribuido Grande (n=5)` têm recall **`0,0000`** no Espaço Original e no VAE (mesmo com `k=5`).
  - **Densidade (2 categorias):** é o único eixo com separação consistente. `Silhouette Densidade (Novas)` é positivo em todos os métodos (máximo no VAE: `0,2420 ± 0,0568` no YOLO e `0,2480 ± 0,0228` no DINOv3 Base), e `kNN Bal. Acc. Densidade (Novas)` atinge `0,7024 ± 0,0062` (YOLO t-SNE) e `0,6523 ± 0,0020` (DINOv3 Base t-SNE), acima do acaso (`0,5000`).
  - **Porte (3 categorias):** separação fraca. `Silhouette Porte (Novas)` é negativo em quase todos os casos, exceto YOLO VAE (`0,1294 ± 0,1163`, alta variância); `kNN Bal. Acc. Porte (Novas)` varia de `0,3370` (YOLO PCA) a `0,4196 ± 0,0114` (YOLO UMAP), pouco acima do acaso (`0,3333`).
- **Complemento em `All` (`resultados/resumo_para_analise.md`, Seção 5):** Todas as métricas de `kNN Bal. Acc.` aumentam ao incluir `obb` (ex.: YOLO UMAP Classe sobe de `0,2717` para `0,4038 ± 0,0176`; YOLO Original Densidade sobe de `0,7017` para `0,8133`; DINOv3 Base t-SNE Classe sobe de `0,2437` para `0,3593`). **Hipótese:** o ganho em `All` combina maior suporte amostral nas classes raras (ex.: `Denso Grande` sobe de `2` para `13`, permitindo 5 *folds* e recall > 0) com o fator confundidor `origem="obb"`, onde `11/13` de `Denso Grande` e `8/13` de `Distribuido Grande` estão concentradas.

### Q3. Quais diferenças podem ser observadas entre as representações produzidas por PCA, t-SNE, UMAP e VAE?

- **PCA (linear, global, determinístico, paramétrico):** explica apenas `21,93%` da variância no YOLO (`PC1=13,38%`, `PC2=8,55%`) e `28,13%` no DINOv3 Base (`PC1=18,46%`, `PC2=9,67%`) (`painel_2x2_classe.png`). Preserva distâncias lineares globais sem distorção, mas tem a menor preservação local (`Trustworthiness = 0,7553` no YOLO e `0,8555` no DINOv3 Base) e os menores `kNN Bal. Acc.` (`Classe Novas`: `0,1931` e `0,1820`; `Densidade Novas`: `0,6074` e `0,5614`).
- **t-SNE (não linear, local, estocástico, transdutivo):** alcança a maior preservação de vizinhança local (`Trustworthiness = 0,9384 ± 0,0003` no YOLO e `0,9641 ± 0,0004` no DINOv3 Base), com altíssima estabilidade entre sementes (`DP ≤ 0,0085`), liderando `kNN Bal. Acc. Densidade (Novas)` em ambos os extratores (`0,7024` e `0,6523`) e `Classe/Porte` no DINOv3 Base (`0,2437` e `0,3953`). Visualmente, espalha os pontos de forma mais uniforme que o UMAP.
- **UMAP (não linear, foco local + parte da topologia global, estocástico, transdutivo):** compacta fortemente os agrupamentos abrindo grandes vazios entre ilhas (`painel_2x2_origem.png`). Obtém `Trustworthiness` elevado (`0,9216 ± 0,0023` no YOLO; `0,9547 ± 0,0007` no DINOv3 Base) e lidera `kNN Bal. Acc. Classe (Novas)` (`0,2717 ± 0,0116`) e `Porte (Novas)` (`0,4196 ± 0,0114`) no YOLO, mas obtém o pior `Silhouette Classe (Novas)` (`-0,2567` no YOLO; `-0,2087` no DINOv3 Base).
- **VAE $\boldsymbol{\mu}$ (não linear, contínuo, estocástico no treino, paramétrico):** evita a fragmentação em ilhas desconexas vista no UMAP, formando uma nuvem contínua com caudas alongadas (`painel_2x2_*.png`). Atinge `Trustworthiness` competitivo (`0,9117 ± 0,0028` no YOLO; `0,9473 ± 0,0024` no DINOv3 Base) e o maior `Silhouette Densidade (Novas)` (`0,2420` e `0,2480`), porém com a maior instabilidade de Silhouette entre sementes (`DP` até `0,1449` no YOLO).
- **Limitações de interpretação:** em **t-SNE** e **UMAP**, tamanhos visuais de clusters e distâncias entre clusters separados não são confiáveis (artefatos da normalização local e da otimização do grafo). Além disso, como ambos otimizam diretamente relações de vizinhança, têm vantagem estrutural intrínseca em `Trustworthiness` e `kNN`.

### Q4. O VAE conseguiu aprender uma representação latente organizada? Como ela se compara às demais técnicas?

- **Medido (`resultados/diagnostico_vae_resumo.csv`, `curvas_perda_vae.png`):** O VAE 2D superou largamente o PCA-2 em reconstrução — **YOLO:** $R^2 = 0{,}5817$ (`MSE/dim = 0,4183`) vs. $0{,}2193$ (`0,7807`); **DINOv3 Base:** $R^2 = 0{,}5323$ (`0,4677`) vs. $0{,}2813$ (`0,7187`) — e manteve ambas as dimensões latentes ativas (`YOLO`: `kl_z1 = 10,7594`, `kl_z2 = 11,3051`; `DINOv3 Base`: `kl_z1 = 5,7752`, `kl_z2 = 5,3703`).
- **Avaliação crítica da regularização ($\beta = 1{,}0$ em alta dimensão):** Embora a projeção seja contínua e informativa (ganho de `+0,1564` no YOLO e `+0,0918` no DINOv3 Base em `Trustworthiness` sobre o PCA), a regularização com $\beta = 1{,}0$ foi **fraca na prática**. Como o MSE soma o erro nas `2048` ou `768` dimensões, a KL (~`22` e ~`11` nats) representa < 3% da perda total. Consequentemente, $\boldsymbol{\mu}$ se espalha muito além do prior $\mathcal{N}(\mathbf{0}, \mathbf{I}_2)$ (`z1 ∈ [-15, 21]` no YOLO; `z1 ∈ [-10, 7,5]` no DINOv3 Base), aproximando-se de um autoencoder não linear pouco regularizado. O teste suplementar (`resultados/suplementar_beta_vae.csv`) confirma o *trade-off*: $\beta = 10$ reduz a KL para `4,8724` mantendo `kNN Classe (Novas) = 0,2206`, enquanto $\beta = 100$ comprime a KL para `1,0997` com queda em `kNN Classe (Novas)` para `0,1918`.
- **Comparação geral:** O VAE supera claramente o PCA em reconstrução, `Trustworthiness` e `kNN Bal. Acc.` e oferece codificador paramétrico reutilizável (`vae.encode`), mas fica ligeiramente abaixo de t-SNE/UMAP em `Trustworthiness` e apresenta alta variância de `Silhouette` entre sementes.

### Q5. Quais características dos métodos (e dos extratores) podem explicar as diferenças observadas?

- **Entre métodos de redução:** o PCA limita-se a 2 direções lineares ($R^2 \le 0{,}2813$); t-SNE e UMAP otimizam vizinhanças locais (`Trustworthiness > 0,92`), distorcendo a geometria global; o VAE combina reconstrução não linear e regularização KL em um mapeamento contínuo, equilibrando estrutura global e preservação local, mas sujeito a mínimos locais distintos entre sementes.
- **Entre extratores (YOLO Treinado `2048D` vs. DINOv3 Base `768D`):**
  - **Medido (`resultados/resumo_para_analise.md`, Seções 4 e 6):** O **DINOv3 Base** obtém maior `Trustworthiness` em todos os métodos 2D (diferenças pareadas estáveis: PCA `+0,1002`, t-SNE `+0,0256 ± 0,0004`, UMAP `+0,0331 ± 0,0023`, VAE `+0,0356 ± 0,0046`) e maior variância no PCA-2 (`28,13%` vs. `21,93%`). O **YOLO Treinado** supera o DINOv3 Base em `kNN Bal. Acc. Densidade (Novas)` no Espaço Original (`0,7017` vs. `0,6382`), PCA (`0,6074` vs. `0,5614`), t-SNE (`0,7024` vs. `0,6523`) e UMAP (`0,6833` vs. `0,6453`), e em `kNN Bal. Acc. Classe (Novas)` no Espaço Original (`0,2638` vs. `0,2268`), UMAP (`-0,0385 ± 0,0126`) e VAE (`-0,0358 ± 0,0159`).
  - **Auditoria de viés controlada pela classe (`resultados/verificacao_vies_origem.csv`):** Ambos separam fortemente `obb` e `novas` dentro de cada classe (`kNN(origem|classe)` entre `0,8549` e `0,9463`), com o DINOv3 Base atingindo valores **maiores ou iguais** ao YOLO em `kNN(origem|classe)` (`Excesso Viés YOLO (Ctrl)` negativo em Original `-0,0428`, t-SNE `-0,0091`, UMAP `-0,0144` e VAE `-0,0312`), enquanto o YOLO tem `Sil.(origem)` maior em todas as representações.
  - **Hipóteses explicativas (e limite causal):** Sem resultados de DINOv3 Treinado nem ablation 768D, **não é possível atribuir as diferenças exclusivamente ao fine-tuning**. As diferenças combinam: (i) dimensionalidade (`768D` vs. `2048D`, facilitando a compressão 2D do DINOv3 Base); (ii) pré-processamento (*crop* + *letterbox* único no DINOv3 vs. *tiling* 640×640 no YOLO); (iii) arquitetura/objetivo (ViT auto-supervisionado vs. CNN OBB); e (iv) diferenças físicas reais entre os lotes `obb` e `novas`, comprovadas pelo `kNN(origem|classe) > 0,90` no próprio DINOv3 Base congelado.

### Separação Visual Não Implica Representação Superior (Aviso do Enunciado)

A inspeção visual isolada dos gráficos de dispersão pode induzir a conclusões equivocadas. Nos painéis 2×2 (`yolo/painel_2x2_origem.png`, `dino_base/painel_2x2_origem.png`), o **UMAP** produz os agrupamentos visualmente mais compactos e separados, mas apresenta o pior `Silhouette Classe (Novas)` (`-0,2567 ± 0,0168` no YOLO e `-0,2087 ± 0,0081` no DINOv3 Base), e sua separação visual mais nítida reflete predominantemente o fator confundidor `origem` (`Sil.(origem) = 0,4583` e `0,3989`), não as 6 classes semânticas. Em contraste, o **t-SNE** (menos fragmentado em ilhas) atinge maior `Trustworthiness` (`0,9384` e `0,9641`) e melhor `kNN Bal. Acc. Densidade (Novas)` (`0,7024` e `0,6523`), e o **VAE**, mesmo formando uma nuvem contínua sem clusters isolados, preserva a vizinhança local com `Trustworthiness = 0,9117` e `0,9473` (muito acima do PCA) e obtém o maior `Silhouette Densidade (Novas)` (`0,2420` e `0,2480`). Assim, `Trustworthiness` e `kNN Bal. Acc.` em `Novas` são indispensáveis para validar se a separação visual reflete proximidade preservada e sinal semântico útil.

---

## 5. Etapa 4 – Tabelas Quantitativas Consolidadas

### Tabela Comparativa Principal – Foco em `Novas` + `Trustworthiness` (`resultados/comparacao_yolo_vs_dino_base.csv`)

| Método | Métrica | YOLO Treinado | DINOv3 Base | Delta (DINO_Base − YOLO) |
| --- | --- | --- | --- | ---: |
| **Espaço Original** | Silhouette Classe (Novas) | 0,0235 | 0,0137 | -0,0098 |
| Espaço Original | Silhouette Densidade (Novas) | 0,1078 | 0,0738 | -0,0340 |
| Espaço Original | Silhouette Porte (Novas) | 0,0714 | 0,0333 | -0,0381 |
| Espaço Original | Trustworthiness ($k=10$) | 1,0000 | 1,0000 | 0,0000 |
| Espaço Original | kNN Bal. Acc. Classe (Novas) | 0,2638 | 0,2268 | -0,0370 |
| Espaço Original | kNN Bal. Acc. Densidade (Novas) | 0,7017 | 0,6382 | -0,0636 |
| Espaço Original | kNN Bal. Acc. Porte (Novas) | 0,3785 | 0,3551 | -0,0234 |
| **PCA (2D)** | Silhouette Classe (Novas) | -0,1685 (det.) | -0,1644 (det.) | 0,0042 |
| PCA (2D) | Silhouette Densidade (Novas) | 0,2097 (det.) | 0,0943 (det.) | -0,1154 |
| PCA (2D) | Silhouette Porte (Novas) | -0,0832 (det.) | -0,0493 (det.) | 0,0338 |
| PCA (2D) | Trustworthiness ($k=10$) | 0,7553 (det.) | 0,8555 (det.) | 0,1002 |
| PCA (2D) | kNN Bal. Acc. Classe (Novas) | 0,1931 (det.) | 0,1820 (det.) | -0,0111 |
| PCA (2D) | kNN Bal. Acc. Densidade (Novas) | 0,6074 (det.) | 0,5614 (det.) | -0,0460 |
| PCA (2D) | kNN Bal. Acc. Porte (Novas) | 0,3370 (det.) | 0,3418 (det.) | 0,0048 |
| **t-SNE (2D)** | Silhouette Classe (Novas) | -0,2104 ± 0,0010 | -0,1328 ± 0,0011 | 0,0775 |
| t-SNE (2D) | Silhouette Densidade (Novas) | 0,1478 ± 0,0011 | 0,1785 ± 0,0008 | 0,0307 |
| t-SNE (2D) | Silhouette Porte (Novas) | -0,1383 ± 0,0009 | -0,0867 ± 0,0017 | 0,0516 |
| t-SNE (2D) | Trustworthiness ($k=10$) | 0,9384 ± 0,0003 | 0,9641 ± 0,0004 | 0,0256 |
| t-SNE (2D) | kNN Bal. Acc. Classe (Novas) | 0,2327 ± 0,0056 | 0,2437 ± 0,0003 | 0,0110 |
| t-SNE (2D) | kNN Bal. Acc. Densidade (Novas) | 0,7024 ± 0,0062 | 0,6523 ± 0,0020 | -0,0501 |
| t-SNE (2D) | kNN Bal. Acc. Porte (Novas) | 0,3931 ± 0,0085 | 0,3953 ± 0,0037 | 0,0022 |
| **UMAP (2D)** | Silhouette Classe (Novas) | -0,2567 ± 0,0168 | -0,2087 ± 0,0081 | 0,0480 |
| UMAP (2D) | Silhouette Densidade (Novas) | 0,1523 ± 0,0048 | 0,2047 ± 0,0060 | 0,0525 |
| UMAP (2D) | Silhouette Porte (Novas) | -0,1521 ± 0,0071 | -0,1675 ± 0,0067 | -0,0154 |
| UMAP (2D) | Trustworthiness ($k=10$) | 0,9216 ± 0,0023 | 0,9547 ± 0,0007 | 0,0331 |
| UMAP (2D) | kNN Bal. Acc. Classe (Novas) | 0,2717 ± 0,0116 | 0,2332 ± 0,0042 | -0,0385 |
| UMAP (2D) | kNN Bal. Acc. Densidade (Novas) | 0,6833 ± 0,0294 | 0,6453 ± 0,0064 | -0,0380 |
| UMAP (2D) | kNN Bal. Acc. Porte (Novas) | 0,4196 ± 0,0114 | 0,3751 ± 0,0160 | -0,0445 |
| **VAE (2D)** | Silhouette Classe (Novas) | -0,0995 ± 0,1449 | -0,1604 ± 0,0640 | -0,0609 |
| VAE (2D) | Silhouette Densidade (Novas) | 0,2420 ± 0,0568 | 0,2480 ± 0,0228 | 0,0060 |
| VAE (2D) | Silhouette Porte (Novas) | 0,1294 ± 0,1163 | -0,0370 ± 0,0432 | -0,1663 |
| VAE (2D) | Trustworthiness ($k=10$) | 0,9117 ± 0,0028 | 0,9473 ± 0,0024 | 0,0356 |
| VAE (2D) | kNN Bal. Acc. Classe (Novas) | 0,2548 ± 0,0148 | 0,2190 ± 0,0086 | -0,0358 |
| VAE (2D) | kNN Bal. Acc. Densidade (Novas) | 0,6539 ± 0,0253 | 0,6433 ± 0,0085 | -0,0106 |
| VAE (2D) | kNN Bal. Acc. Porte (Novas) | 0,3926 ± 0,0147 | 0,3816 ± 0,0266 | -0,0110 |

### Auditoria de Viés por Origem (`resultados/verificacao_vies_origem.csv`)

| Representação | DINO_Base Sil.(origem) | YOLO Sil.(origem) | DINO_Base kNN(origem) | YOLO kNN(origem) | Excesso Viés YOLO (Bruto) | DINO_Base kNN(origem\|classe) | YOLO kNN(origem\|classe) | Excesso Viés YOLO (Ctrl) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Espaço Original | 0,0788 | 0,1582 | 0,9771 | 0,9441 | -0,0330 | 0,9428 | 0,9000 | -0,0428 |
| PCA | 0,2140 | 0,3799 | 0,8667 | 0,8862 | 0,0195 | 0,8549 | 0,8557 | 0,0007 |
| t-SNE | 0,2787 | 0,3743 | 0,9896 | 0,9574 | -0,0322 | 0,9397 | 0,9305 | -0,0091 |
| UMAP | 0,3989 | 0,4583 | 0,9878 | 0,9677 | -0,0201 | 0,9463 | 0,9319 | -0,0144 |
| VAE | 0,2437 | 0,4374 | 0,9571 | 0,9367 | -0,0205 | 0,9088 | 0,8775 | -0,0312 |

---

## 6. Auditoria Técnica, Limitações e Ameaças à Validade

1. **Instabilidade do Silhouette do VAE entre sementes (`5` sementes: 42–46):** no YOLO VAE 2D, `Silhouette Classe (Novas)` varia de `-0,2631` (seed 42) a `+0,1225` (seed 46), gerando `DP = 0,1449` (`yolo/metricas_robustez_seeds.csv`). Nas diferenças pareadas (`diferencas_pareadas_dino_base_vs_yolo.csv`), o DP supera a diferença média em `VAE (2D)` para Silhouette de Classe/Densidade e kNN de Densidade/Porte, impedindo conclusões categóricas sobre diferenças pequenas.
2. **Desbalanceamento extremo e classes raras:** em `Novas`, `Denso Grande` (`n = 2`) e `Distribuido Grande` (`n = 5`) têm recall `0,0000` em todas as representações e valores de $k$ avaliados (`recall_por_classe.csv`), além de forçar o `StratifiedKFold` de `kNN Bal. Acc. Classe (Novas)` a reduzir para **2 *folds*** (enquanto `All` usa 5 *folds*). Na auditoria por classe (`diagnostico_origem_por_classe.csv`), as 3 classes menores colapsam para `kNN_BalAcc_origem = 0,5000`.
3. **Diferença de domínio e possível sobreposição em `obb`:** o lote `obb` (`n = 277`) pode conter imagens vistas no treino do YOLO e difere fisicamente de `novas`, como evidenciado por `kNN(origem|classe) = 0,9428` no Espaço Original do DINOv3 Base congelado. Isso contamina métricas em `All` e domina visualmente os painéis 2×2 (plotados em `All`, seed 42).
4. **Regularização KL fraca com $\beta = 1{,}0$:** a soma do MSE em alta dimensão domina a perda total (~97%–98%), levando a $\text{KL} = 22{,}06$ (YOLO) e $11{,}15$ (DINOv3 Base) e a escalas latentes amplas, além de `r2_vae` ser medido sobre todas as 1010 amostras (85% usadas no treino).
5. **Ajuste transdutivo vs. validação e viés de vizinhança:** PCA, t-SNE e UMAP são ajustados sobre todas as 1010 amostras, enquanto o VAE reserva 15% para validação; avaliar kNN diretamente no espaço 2D favorece estruturalmente t-SNE e UMAP.
6. **Ausência de controle de fine-tuning no DINOv3:** sem DINOv3 Treinado e ablation `768D`, não é possível isolar causalmente arquitetura, pré-processamento, dimensionalidade e treinamento no OBB.

---

## 7. Conclusão

O VAE 2D convergiu sem colapso posterior e superou o PCA-2 em reconstrução ($R^2 = 0{,}5817$ vs. $0{,}2193$ no YOLO; $0{,}5323$ vs. $0{,}2813$ no DINOv3 Base) e preservação local (`Trustworthiness = 0,9117` e `0,9473`), oferecendo um codificador paramétrico contínuo competitivo com t-SNE e UMAP em `kNN Bal. Acc. Densidade (Novas)`, embora com alta variância de `Silhouette` entre sementes e regularização KL fraca com $\beta = 1$. Em `Novas`, apenas **densidade** apresentou separação consistente (`kNN Bal. Acc.` até `0,7024`), enquanto **classe (6)** e **porte (3)** sofreram forte sobreposição e recall nulo nas classes raras. Por fim, a auditoria controlada por classe revelou que a separação entre `obb` e `novas` ocorre inclusive no DINOv3 Base congelado (`kNN(origem|classe) = 0,9428`), evidenciando diferença física entre lotes e reforçando que separação visual isolada não garante superioridade semântica.

---

## 8. Roteiro de Apresentação em Vídeo (Até 20 Minutos — Meta: ~18 min)

> Prioriza o extrator principal (**YOLO Treinado `2048D`**) nos detalhes; **DINOv3 Base (`768D`)** e **auditoria de viés** entram como complemento no bloco final. *(Se o trabalho for individual, ignore a coluna "Divisão".)*

| Bloco | Tempo | Acumulado | Divisão (Dupla) | Conteúdo | Figuras / Arquivos |
| --- | ---: | ---: | --- | --- | --- |
| **1. Abertura e Dataset** | 2,5 min | 2,5 min | Pessoa A | Objetivo; $N = 1010$ (`733 novas`, `277 obb`); 6 classes, 2 densidades, 3 portes; desbalanceamento (`Distribuido Medio = 65,74%`, `Denso Grande = 2` em `novas`); dimensões (`2048D` e `768D`) e `StandardScaler`. | `resumo_para_analise.md` (Seção 1), `crosstab_classe_origem.csv` |
| **2. Arquitetura e Configs do VAE** | 2,5 min | 5,0 min | Pessoa A | Encoder/Decoder simétricos, `GELU`, `Dropout(0.10)`, reparametrização, `AdamW`, 200 épocas, *KL warmup* 40, val 15%, $\beta = 1{,}0$, 5 sementes (`42..46`) e justificativa do latente 2D. | Seção 1 do notebook, `resultados/config.json` |
| **3. Perdas, Convergência e Estabilidade** | 2,5 min | 7,5 min | Pessoa B | Recon, KL total, Perda Total e KL($z_1, z_2$); melhores épocas (`196` e `166`); ausência de colapso posterior vs. KL alta e regularização fraca; $R^2$ VAE vs. PCA-2; menção ao suplementar $\beta \in \{1, 10, 100\}$. | `yolo/curvas_perda_vae.png`, `dino_base/curvas_perda_vae.png`, `diagnostico_vae_resumo.csv`, `suplementar_beta_vae.csv` |
| **4. Gráficos Comparativos (4 Métodos)** | 3,5 min | 11,0 min | Pessoa A | PCA, t-SNE, UMAP e VAE ($\boldsymbol{\mu}$) no **YOLO**: densidade (partição parcial), classe e porte (sobreposição). Comparação visual das propriedades de cada técnica. | `yolo/painel_2x2_densidade.png`, `yolo/painel_2x2_classe.png`, `yolo/painel_2x2_porte.png` |
| **5. Avaliação Quantitativa** | 3,5 min | 14,5 min | Pessoa B | Condições equivalentes e justificativa das métricas. Tabela principal (`Novas`, 5 sementes): PCA pior em `Trustworthiness`/`kNN`; t-SNE/UMAP líderes locais; VAE competitivo mas instável em `Silhouette`; `k=5` e recall `0,0000` nas classes raras. | `yolo/comparacao_metricas_quantitativas.png`, `comparacao_modelos_resumo.png`, `resumo_para_analise.md` (Seções 4, 8 e 9) |
| **6. Discussão Crítica, DINOv3 Base, Viés e Conclusão** | 3,5 min | 18,0 min | Pessoa A + B | Contraste **YOLO vs. DINOv3 Base** (diferenças pareadas); auditoria de viés (`kNN(origem\|classe) > 0,90` mesmo no DINOv3 Base); separação visual ≠ superioridade; limitações e conclusão. | `yolo/painel_2x2_origem.png`, `dino_base/painel_2x2_origem.png`, `verificacao_vies_origem.csv`, `diferencas_pareadas_dino_base_vs_yolo.csv` |

---

## 9. Checklist Contra a Rubrica (`prova_2.md`)

| Critério | Pontos | Status | Situação e Pendências |
| --- | ---: | --- | --- |
| **Implementação correta e treinamento do VAE** | 3,0 | **Atendido** | Encoder, $\boldsymbol{\mu}$/$\log\boldsymbol{\sigma}^2$, reparametrização, decoder, perda Recon+KL, justificativas e curvas (`curvas_perda_vae.png`) prontos. Decisão por `latent_dim = 2` justificada diante do erro tipográfico "bidimensional (3D)" na linha 54 de `prova_2.md`. |
| **Aplicação dos métodos PCA, t-SNE e UMAP** | 1,5 | **Atendido** | Aplicados às mesmas *features* padronizadas em 2D com configurações e 5 sementes em `resultados/config.json`. |
| **Visualizações e análise comparativa** | 2,0 | **Parcial** | Gráficos com títulos, eixos e legendas gerados. **Falta:** colar as Seções 4, 6 e 7 deste documento na Seção 4 do `prova_2.ipynb`. |
| **Avaliação quantitativa e interpretação** | 1,5 | **Parcial** | Silhouette, Trustworthiness, kNN (`k=10` e `k=5`), recall por classe, $R^2$ e auditoria de viés executados em condições equivalentes. **Falta:** colar a interpretação final no notebook. |
| **Organização, reprodutibilidade e entrega** | 1,0 | **Atendido** | Código modular, `config.json` e pesos validados (`vae_yolo.pt`, `vae_dino_base.pt`). Verificar se o `.ipynb` final será entregue **com saídas salvas** após colar o texto. |
| **Apresentação em vídeo ($\le 20$ min)** | 1,0 | **Pendente** | Roteiro de ~18 min pronto na Seção 8. **Falta:** gravar e disponibilizar o link acessível ao professor. |
| **Total** | **10,0** | — | — |

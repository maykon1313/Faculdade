# Resumo Quantitativo para Análise – Prova 2 (VAE vs. PCA, t-SNE e UMAP)

## 1. Dataset e Extratores
- **Total de instâncias (N):** 1010

### Extratores e Dimensionalidades
| Key | Modelo | Parquet | Dimensão | Hidden Dims (VAE) |
| --- | --- | --- | --- | --- |
| yolo | YOLO Treinado | features_yolo.parquet | 2048 | [512, 128] |
| dino_base | DINOv3 Base | features_dino_base.parquet | 768 | [256, 64] |

### Contagem por Classe
| Classe | n | % |
| --- | --- | --- |
| Distribuido Medio | 664 | 65.74 |
| Denso Medio | 195 | 19.31 |
| Distribuido Pequeno | 101 | 10.00 |
| Denso Pequeno | 24 | 2.38 |
| Denso Grande | 13 | 1.29 |
| Distribuido Grande | 13 | 1.29 |

### Contagem por Origem
| Origem | n | % |
| --- | --- | --- |
| novas | 733 | 72.57 |
| obb | 277 | 27.43 |

### Crosstab Classe × Origem
| classe | novas | obb | All |
| --- | --- | --- | --- |
| Denso Grande | 2 | 11 | 13 |
| Denso Medio | 99 | 96 | 195 |
| Denso Pequeno | 18 | 6 | 24 |
| Distribuido Grande | 5 | 8 | 13 |
| Distribuido Medio | 540 | 124 | 664 |
| Distribuido Pequeno | 69 | 32 | 101 |
| All | 733 | 277 | 1010 |

## 2. Configurações e Sementes
- **Semente principal:** `42`
- **Sementes de robustez (5):** `[42, 43, 44, 45, 46]`
- **Device:** `cuda`
- **VAE:** `{"latent_dim": 2, "activation": "GELU", "dropout": 0.1, "optimizer": "AdamW", "lr": 0.001, "weight_decay": 0.0001, "batch_size": 64, "epochs": 200, "val_size": 0.15, "beta_val": 1.0, "kl_warmup_epochs": 40, "logvar_clip": [-10.0, 10.0]}`
- **PCA:** `{"n_components": 2, "svd_solver": "full", "random_state": 42}`
- **t-SNE:** `{"n_components": 2, "perplexity": 30, "init": "pca", "learning_rate": "auto", "random_state": 42}`
- **UMAP:** `{"n_components": 2, "n_neighbors": 15, "min_dist": 0.1, "metric": "euclidean", "random_state": 42}`
- **Avaliação:** `{"trustworthiness_n_neighbors": 10, "knn_n_neighbors": 10, "knn_sensitivity_k": 5, "knn_cv_folds": 5}`

## 3. Diagnóstico dos VAEs: Melhor Época, KL por Dimensão e R² de Reconstrução (VAE vs. PCA-2)
| modelo | input_dim | best_epoch | best_val_loss_beta1 | mse_per_dim_vae | r2_vae | mse_per_dim_pca2 | r2_pca2 | kl_total | kl_z1 | kl_z2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| YOLO Treinado | 2048 | 196 | 1075.2657 | 0.4183 | 0.5817 | 0.7807 | 0.2193 | 22.0646 | 10.7594 | 11.3051 |
| DINOv3 Base | 768 | 166 | 406.4844 | 0.4677 | 0.5323 | 0.7187 | 0.2813 | 11.1455 | 5.7752 | 5.3703 |

## 4. Tabela Comparativa Principal – Foco em Novas + Trustworthiness (Média ± DP em 5 sementes)
| Método | Métrica | YOLO Treinado | DINOv3 Base | Delta (DINO_Base - YOLO) |
| --- | --- | --- | --- | --- |
| Espaço Original | Silhouette Classe (Novas) | 0.0235 | 0.0137 | -0.0098 |
| Espaço Original | Silhouette Densidade (Novas) | 0.1078 | 0.0738 | -0.0340 |
| Espaço Original | Silhouette Porte (Novas) | 0.0714 | 0.0333 | -0.0381 |
| Espaço Original | Trustworthiness (k=10) | 1.0000 | 1.0000 | 0.0000 |
| Espaço Original | kNN Bal. Acc. Classe (Novas) | 0.2638 | 0.2268 | -0.0370 |
| Espaço Original | kNN Bal. Acc. Densidade (Novas) | 0.7017 | 0.6382 | -0.0636 |
| Espaço Original | kNN Bal. Acc. Porte (Novas) | 0.3785 | 0.3551 | -0.0234 |
| PCA (2D) | Silhouette Classe (Novas) | -0.1685 (det.) | -0.1644 (det.) | 0.0042 |
| PCA (2D) | Silhouette Densidade (Novas) | 0.2097 (det.) | 0.0943 (det.) | -0.1154 |
| PCA (2D) | Silhouette Porte (Novas) | -0.0832 (det.) | -0.0493 (det.) | 0.0338 |
| PCA (2D) | Trustworthiness (k=10) | 0.7553 (det.) | 0.8555 (det.) | 0.1002 |
| PCA (2D) | kNN Bal. Acc. Classe (Novas) | 0.1931 (det.) | 0.1820 (det.) | -0.0111 |
| PCA (2D) | kNN Bal. Acc. Densidade (Novas) | 0.6074 (det.) | 0.5614 (det.) | -0.0460 |
| PCA (2D) | kNN Bal. Acc. Porte (Novas) | 0.3370 (det.) | 0.3418 (det.) | 0.0048 |
| t-SNE (2D) | Silhouette Classe (Novas) | -0.2104 ± 0.0010 | -0.1328 ± 0.0011 | 0.0775 |
| t-SNE (2D) | Silhouette Densidade (Novas) | 0.1478 ± 0.0011 | 0.1785 ± 0.0008 | 0.0307 |
| t-SNE (2D) | Silhouette Porte (Novas) | -0.1383 ± 0.0009 | -0.0867 ± 0.0017 | 0.0516 |
| t-SNE (2D) | Trustworthiness (k=10) | 0.9384 ± 0.0003 | 0.9641 ± 0.0004 | 0.0256 |
| t-SNE (2D) | kNN Bal. Acc. Classe (Novas) | 0.2327 ± 0.0056 | 0.2437 ± 0.0003 | 0.0110 |
| t-SNE (2D) | kNN Bal. Acc. Densidade (Novas) | 0.7024 ± 0.0062 | 0.6523 ± 0.0020 | -0.0501 |
| t-SNE (2D) | kNN Bal. Acc. Porte (Novas) | 0.3931 ± 0.0085 | 0.3953 ± 0.0037 | 0.0022 |
| UMAP (2D) | Silhouette Classe (Novas) | -0.2567 ± 0.0168 | -0.2087 ± 0.0081 | 0.0480 |
| UMAP (2D) | Silhouette Densidade (Novas) | 0.1523 ± 0.0048 | 0.2047 ± 0.0060 | 0.0525 |
| UMAP (2D) | Silhouette Porte (Novas) | -0.1521 ± 0.0071 | -0.1675 ± 0.0067 | -0.0154 |
| UMAP (2D) | Trustworthiness (k=10) | 0.9216 ± 0.0023 | 0.9547 ± 0.0007 | 0.0331 |
| UMAP (2D) | kNN Bal. Acc. Classe (Novas) | 0.2717 ± 0.0116 | 0.2332 ± 0.0042 | -0.0385 |
| UMAP (2D) | kNN Bal. Acc. Densidade (Novas) | 0.6833 ± 0.0294 | 0.6453 ± 0.0064 | -0.0380 |
| UMAP (2D) | kNN Bal. Acc. Porte (Novas) | 0.4196 ± 0.0114 | 0.3751 ± 0.0160 | -0.0445 |
| VAE (2D) | Silhouette Classe (Novas) | -0.0995 ± 0.1449 | -0.1604 ± 0.0640 | -0.0609 |
| VAE (2D) | Silhouette Densidade (Novas) | 0.2420 ± 0.0568 | 0.2480 ± 0.0228 | 0.0060 |
| VAE (2D) | Silhouette Porte (Novas) | 0.1294 ± 0.1163 | -0.0370 ± 0.0432 | -0.1663 |
| VAE (2D) | Trustworthiness (k=10) | 0.9117 ± 0.0028 | 0.9473 ± 0.0024 | 0.0356 |
| VAE (2D) | kNN Bal. Acc. Classe (Novas) | 0.2548 ± 0.0148 | 0.2190 ± 0.0086 | -0.0358 |
| VAE (2D) | kNN Bal. Acc. Densidade (Novas) | 0.6539 ± 0.0253 | 0.6433 ± 0.0085 | -0.0106 |
| VAE (2D) | kNN Bal. Acc. Porte (Novas) | 0.3926 ± 0.0147 | 0.3816 ± 0.0266 | -0.0110 |

## 5. Tabela Comparativa Complementar – Subconjunto All (Média ± DP em 5 sementes)
| Método | Métrica | YOLO Treinado | DINOv3 Base | Delta (DINO_Base - YOLO) |
| --- | --- | --- | --- | --- |
| Espaço Original | Silhouette Classe (All) | 0.0293 | -0.0090 | -0.0383 |
| Espaço Original | Silhouette Densidade (All) | 0.0995 | 0.0601 | -0.0394 |
| Espaço Original | Silhouette Porte (All) | 0.0557 | 0.0112 | -0.0445 |
| Espaço Original | kNN Bal. Acc. Classe (All) | 0.3859 | 0.3266 | -0.0593 |
| Espaço Original | kNN Bal. Acc. Densidade (All) | 0.8133 | 0.7786 | -0.0347 |
| Espaço Original | kNN Bal. Acc. Porte (All) | 0.4671 | 0.3916 | -0.0756 |
| PCA (2D) | Silhouette Classe (All) | -0.1416 (det.) | -0.1755 (det.) | -0.0339 |
| PCA (2D) | Silhouette Densidade (All) | 0.2372 (det.) | 0.0977 (det.) | -0.1396 |
| PCA (2D) | Silhouette Porte (All) | -0.0778 (det.) | -0.0722 (det.) | 0.0057 |
| PCA (2D) | kNN Bal. Acc. Classe (All) | 0.2756 (det.) | 0.2649 (det.) | -0.0107 |
| PCA (2D) | kNN Bal. Acc. Densidade (All) | 0.7445 (det.) | 0.6698 (det.) | -0.0746 |
| PCA (2D) | kNN Bal. Acc. Porte (All) | 0.3474 (det.) | 0.3618 (det.) | 0.0144 |
| t-SNE (2D) | Silhouette Classe (All) | -0.1310 ± 0.0005 | -0.1979 ± 0.0006 | -0.0670 |
| t-SNE (2D) | Silhouette Densidade (All) | 0.2057 ± 0.0018 | 0.1682 ± 0.0010 | -0.0375 |
| t-SNE (2D) | Silhouette Porte (All) | -0.0748 ± 0.0016 | -0.1196 ± 0.0024 | -0.0448 |
| t-SNE (2D) | kNN Bal. Acc. Classe (All) | 0.3142 ± 0.0078 | 0.3593 ± 0.0041 | 0.0451 |
| t-SNE (2D) | kNN Bal. Acc. Densidade (All) | 0.7942 ± 0.0038 | 0.7717 ± 0.0021 | -0.0225 |
| t-SNE (2D) | kNN Bal. Acc. Porte (All) | 0.4193 ± 0.0089 | 0.4603 ± 0.0012 | 0.0411 |
| UMAP (2D) | Silhouette Classe (All) | -0.2202 ± 0.0091 | -0.2530 ± 0.0097 | -0.0328 |
| UMAP (2D) | Silhouette Densidade (All) | 0.1501 ± 0.0145 | 0.1712 ± 0.0130 | 0.0211 |
| UMAP (2D) | Silhouette Porte (All) | -0.0549 ± 0.0135 | -0.0767 ± 0.0126 | -0.0218 |
| UMAP (2D) | kNN Bal. Acc. Classe (All) | 0.4038 ± 0.0176 | 0.3286 ± 0.0252 | -0.0752 |
| UMAP (2D) | kNN Bal. Acc. Densidade (All) | 0.7805 ± 0.0036 | 0.7689 ± 0.0085 | -0.0116 |
| UMAP (2D) | kNN Bal. Acc. Porte (All) | 0.4875 ± 0.0226 | 0.4166 ± 0.0290 | -0.0709 |
| VAE (2D) | Silhouette Classe (All) | -0.0060 ± 0.0541 | -0.1244 ± 0.0496 | -0.1184 |
| VAE (2D) | Silhouette Densidade (All) | 0.2321 ± 0.0241 | 0.2318 ± 0.0369 | -0.0003 |
| VAE (2D) | Silhouette Porte (All) | 0.1179 ± 0.0808 | -0.0993 ± 0.0574 | -0.2172 |
| VAE (2D) | kNN Bal. Acc. Classe (All) | 0.3727 ± 0.0469 | 0.3413 ± 0.0270 | -0.0314 |
| VAE (2D) | kNN Bal. Acc. Densidade (All) | 0.7711 ± 0.0208 | 0.7592 ± 0.0090 | -0.0119 |
| VAE (2D) | kNN Bal. Acc. Porte (All) | 0.4637 ± 0.0227 | 0.4274 ± 0.0414 | -0.0363 |

## 6. Diferenças Pareadas por Semente (DINOv3 Base − YOLO Treinado)
| Método | Métrica | Delta Médio | Delta DP | seed_42 | seed_43 | seed_44 | seed_45 | seed_46 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PCA (2D) | Silhouette Classe (Novas) | 0.0042 | 0.0000 | 0.0042 | 0.0042 | 0.0042 | 0.0042 | 0.0042 |
| PCA (2D) | Silhouette Densidade (Novas) | -0.1154 | 0.0000 | -0.1154 | -0.1154 | -0.1154 | -0.1154 | -0.1154 |
| PCA (2D) | Silhouette Porte (Novas) | 0.0338 | 0.0000 | 0.0338 | 0.0338 | 0.0338 | 0.0338 | 0.0338 |
| PCA (2D) | Trustworthiness (k=10) | 0.1002 | 0.0000 | 0.1002 | 0.1002 | 0.1002 | 0.1002 | 0.1002 |
| PCA (2D) | kNN Bal. Acc. Classe (Novas) | -0.0111 | 0.0000 | -0.0111 | -0.0111 | -0.0111 | -0.0111 | -0.0111 |
| PCA (2D) | kNN Bal. Acc. Densidade (Novas) | -0.0460 | 0.0000 | -0.0460 | -0.0460 | -0.0460 | -0.0460 | -0.0460 |
| PCA (2D) | kNN Bal. Acc. Porte (Novas) | 0.0048 | 0.0000 | 0.0048 | 0.0048 | 0.0048 | 0.0048 | 0.0048 |
| t-SNE (2D) | Silhouette Classe (Novas) | 0.0775 | 0.0018 | 0.0749 | 0.0778 | 0.0767 | 0.0792 | 0.0791 |
| t-SNE (2D) | Silhouette Densidade (Novas) | 0.0307 | 0.0010 | 0.0298 | 0.0305 | 0.0320 | 0.0298 | 0.0315 |
| t-SNE (2D) | Silhouette Porte (Novas) | 0.0516 | 0.0023 | 0.0478 | 0.0519 | 0.0518 | 0.0538 | 0.0527 |
| t-SNE (2D) | Trustworthiness (k=10) | 0.0256 | 0.0004 | 0.0250 | 0.0255 | 0.0261 | 0.0257 | 0.0260 |
| t-SNE (2D) | kNN Bal. Acc. Classe (Novas) | 0.0110 | 0.0058 | 0.0181 | 0.0117 | 0.0020 | 0.0130 | 0.0103 |
| t-SNE (2D) | kNN Bal. Acc. Densidade (Novas) | -0.0501 | 0.0079 | -0.0612 | -0.0479 | -0.0529 | -0.0397 | -0.0487 |
| t-SNE (2D) | kNN Bal. Acc. Porte (Novas) | 0.0022 | 0.0105 | 0.0143 | 0.0101 | -0.0120 | -0.0031 | 0.0017 |
| UMAP (2D) | Silhouette Classe (Novas) | 0.0480 | 0.0191 | 0.0398 | 0.0188 | 0.0658 | 0.0615 | 0.0542 |
| UMAP (2D) | Silhouette Densidade (Novas) | 0.0525 | 0.0050 | 0.0514 | 0.0520 | 0.0465 | 0.0518 | 0.0605 |
| UMAP (2D) | Silhouette Porte (Novas) | -0.0154 | 0.0096 | -0.0172 | -0.0289 | -0.0029 | -0.0107 | -0.0174 |
| UMAP (2D) | Trustworthiness (k=10) | 0.0331 | 0.0023 | 0.0358 | 0.0319 | 0.0351 | 0.0324 | 0.0303 |
| UMAP (2D) | kNN Bal. Acc. Classe (Novas) | -0.0385 | 0.0126 | -0.0392 | -0.0594 | -0.0345 | -0.0261 | -0.0335 |
| UMAP (2D) | kNN Bal. Acc. Densidade (Novas) | -0.0380 | 0.0329 | -0.0291 | -0.0787 | -0.0424 | 0.0110 | -0.0508 |
| UMAP (2D) | kNN Bal. Acc. Porte (Novas) | -0.0445 | 0.0204 | -0.0571 | -0.0206 | -0.0702 | -0.0283 | -0.0463 |
| VAE (2D) | Silhouette Classe (Novas) | -0.0609 | 0.1514 | 0.0907 | -0.0915 | 0.0072 | -0.0052 | -0.3058 |
| VAE (2D) | Silhouette Densidade (Novas) | 0.0060 | 0.0625 | 0.1070 | -0.0106 | -0.0523 | 0.0197 | -0.0337 |
| VAE (2D) | Silhouette Porte (Novas) | -0.1663 | 0.1176 | -0.3361 | -0.0586 | -0.0520 | -0.1773 | -0.2077 |
| VAE (2D) | Trustworthiness (k=10) | 0.0356 | 0.0046 | 0.0349 | 0.0393 | 0.0359 | 0.0395 | 0.0282 |
| VAE (2D) | kNN Bal. Acc. Classe (Novas) | -0.0358 | 0.0159 | -0.0481 | -0.0215 | -0.0573 | -0.0253 | -0.0268 |
| VAE (2D) | kNN Bal. Acc. Densidade (Novas) | -0.0106 | 0.0292 | -0.0456 | 0.0057 | -0.0259 | -0.0174 | 0.0299 |
| VAE (2D) | kNN Bal. Acc. Porte (Novas) | -0.0110 | 0.0283 | -0.0272 | -0.0513 | 0.0139 | 0.0146 | -0.0052 |

## 7. Auditoria de Viés por Origem (Bruta e Controlada por Classe)
| Representação | DINO_Base Sil.(origem) | YOLO Sil.(origem) | DINO_Base kNN(origem) | YOLO kNN(origem) | Excesso Viés YOLO (Bruto) | DINO_Base kNN(origem|classe) | YOLO kNN(origem|classe) | Excesso Viés YOLO (Ctrl) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Espaço Original | 0.0788 | 0.1582 | 0.9771 | 0.9441 | -0.0330 | 0.9428 | 0.9000 | -0.0428 |
| PCA | 0.2140 | 0.3799 | 0.8667 | 0.8862 | 0.0195 | 0.8549 | 0.8557 | 0.0007 |
| t-SNE | 0.2787 | 0.3743 | 0.9896 | 0.9574 | -0.0322 | 0.9397 | 0.9305 | -0.0091 |
| UMAP | 0.3989 | 0.4583 | 0.9878 | 0.9677 | -0.0201 | 0.9463 | 0.9319 | -0.0144 |
| VAE | 0.2437 | 0.4374 | 0.9571 | 0.9367 | -0.0205 | 0.9088 | 0.8775 | -0.0312 |

## 8. Sensibilidade kNN (k=10 vs. k=5)
| Modelo | Método | k | kNN Bal. Acc. Classe (Novas) | kNN Bal. Acc. Classe (All) | kNN Bal. Acc. Densidade (Novas) | kNN Bal. Acc. Porte (Novas) |
| --- | --- | --- | --- | --- | --- | --- |
| YOLO Treinado | Espaço Original | 10 | 0.2638 | 0.3859 | 0.7017 | 0.3785 |
| YOLO Treinado | Espaço Original | 5 | 0.3105 | 0.5284 | 0.7350 | 0.4263 |
| YOLO Treinado | PCA (2D) | 10 | 0.1931 | 0.2756 | 0.6074 | 0.3370 |
| YOLO Treinado | PCA (2D) | 5 | 0.2062 | 0.3147 | 0.6118 | 0.3386 |
| YOLO Treinado | t-SNE (2D) | 10 | 0.2259 | 0.3222 | 0.7100 | 0.3876 |
| YOLO Treinado | t-SNE (2D) | 5 | 0.2784 | 0.5002 | 0.6949 | 0.4226 |
| YOLO Treinado | UMAP (2D) | 10 | 0.2710 | 0.3955 | 0.6808 | 0.4252 |
| YOLO Treinado | UMAP (2D) | 5 | 0.3135 | 0.4887 | 0.7097 | 0.4322 |
| YOLO Treinado | VAE (2D) | 10 | 0.2665 | 0.3742 | 0.6834 | 0.3921 |
| YOLO Treinado | VAE (2D) | 5 | 0.2786 | 0.4646 | 0.6964 | 0.4322 |
| DINOv3 Base | Espaço Original | 10 | 0.2268 | 0.3266 | 0.6382 | 0.3551 |
| DINOv3 Base | Espaço Original | 5 | 0.2686 | 0.4519 | 0.6501 | 0.4027 |
| DINOv3 Base | PCA (2D) | 10 | 0.1820 | 0.2649 | 0.5614 | 0.3418 |
| DINOv3 Base | PCA (2D) | 5 | 0.2033 | 0.2976 | 0.5445 | 0.3595 |
| DINOv3 Base | t-SNE (2D) | 10 | 0.2440 | 0.3663 | 0.6488 | 0.4018 |
| DINOv3 Base | t-SNE (2D) | 5 | 0.2749 | 0.4281 | 0.6626 | 0.4415 |
| DINOv3 Base | UMAP (2D) | 10 | 0.2318 | 0.3113 | 0.6517 | 0.3681 |
| DINOv3 Base | UMAP (2D) | 5 | 0.2627 | 0.4583 | 0.6413 | 0.4365 |
| DINOv3 Base | VAE (2D) | 10 | 0.2184 | 0.3261 | 0.6379 | 0.3649 |
| DINOv3 Base | VAE (2D) | 5 | 0.2418 | 0.4130 | 0.6480 | 0.4129 |

## 9. Recall por Classe (Espaço Original e VAE 2D)
| Modelo | Representação | Subconjunto | k | Classe | n_amostras | Recall |
| --- | --- | --- | --- | --- | --- | --- |
| YOLO Treinado | Espaço Original | Novas | 10 | Denso Grande | 2 | 0.0000 |
| YOLO Treinado | Espaço Original | Novas | 10 | Denso Medio | 99 | 0.4242 |
| YOLO Treinado | Espaço Original | Novas | 10 | Denso Pequeno | 18 | 0.1667 |
| YOLO Treinado | Espaço Original | Novas | 10 | Distribuido Grande | 5 | 0.0000 |
| YOLO Treinado | Espaço Original | Novas | 10 | Distribuido Medio | 540 | 0.9630 |
| YOLO Treinado | Espaço Original | Novas | 10 | Distribuido Pequeno | 69 | 0.0290 |
| YOLO Treinado | Espaço Original | Novas | 5 | Denso Grande | 2 | 0.0000 |
| YOLO Treinado | Espaço Original | Novas | 5 | Denso Medio | 99 | 0.5152 |
| YOLO Treinado | Espaço Original | Novas | 5 | Denso Pequeno | 18 | 0.2778 |
| YOLO Treinado | Espaço Original | Novas | 5 | Distribuido Grande | 5 | 0.0000 |
| YOLO Treinado | Espaço Original | Novas | 5 | Distribuido Medio | 540 | 0.9389 |
| YOLO Treinado | Espaço Original | Novas | 5 | Distribuido Pequeno | 69 | 0.1304 |
| YOLO Treinado | Espaço Original | All | 10 | Denso Grande | 13 | 0.2308 |
| YOLO Treinado | Espaço Original | All | 10 | Denso Medio | 195 | 0.7179 |
| YOLO Treinado | Espaço Original | All | 10 | Denso Pequeno | 24 | 0.2083 |
| YOLO Treinado | Espaço Original | All | 10 | Distribuido Grande | 13 | 0.0769 |
| YOLO Treinado | Espaço Original | All | 10 | Distribuido Medio | 664 | 0.9428 |
| YOLO Treinado | Espaço Original | All | 10 | Distribuido Pequeno | 101 | 0.1683 |
| YOLO Treinado | Espaço Original | All | 5 | Denso Grande | 13 | 0.4615 |
| YOLO Treinado | Espaço Original | All | 5 | Denso Medio | 195 | 0.7590 |
| YOLO Treinado | Espaço Original | All | 5 | Denso Pequeno | 24 | 0.5000 |
| YOLO Treinado | Espaço Original | All | 5 | Distribuido Grande | 13 | 0.3077 |
| YOLO Treinado | Espaço Original | All | 5 | Distribuido Medio | 664 | 0.9202 |
| YOLO Treinado | Espaço Original | All | 5 | Distribuido Pequeno | 101 | 0.2574 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Denso Grande | 2 | 0.0000 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Denso Medio | 99 | 0.4242 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Denso Pequeno | 18 | 0.1667 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Distribuido Grande | 5 | 0.0000 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Distribuido Medio | 540 | 0.9352 |
| YOLO Treinado | VAE (2D) | Novas | 10 | Distribuido Pequeno | 69 | 0.0725 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Denso Grande | 2 | 0.0000 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Denso Medio | 99 | 0.3939 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Denso Pequeno | 18 | 0.2778 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Distribuido Grande | 5 | 0.0000 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Distribuido Medio | 540 | 0.8833 |
| YOLO Treinado | VAE (2D) | Novas | 5 | Distribuido Pequeno | 69 | 0.1159 |
| YOLO Treinado | VAE (2D) | All | 10 | Denso Grande | 13 | 0.0000 |
| YOLO Treinado | VAE (2D) | All | 10 | Denso Medio | 195 | 0.6718 |
| YOLO Treinado | VAE (2D) | All | 10 | Denso Pequeno | 24 | 0.1667 |
| YOLO Treinado | VAE (2D) | All | 10 | Distribuido Grande | 13 | 0.3077 |
| YOLO Treinado | VAE (2D) | All | 10 | Distribuido Medio | 664 | 0.8855 |
| YOLO Treinado | VAE (2D) | All | 10 | Distribuido Pequeno | 101 | 0.2178 |
| YOLO Treinado | VAE (2D) | All | 5 | Denso Grande | 13 | 0.2308 |
| YOLO Treinado | VAE (2D) | All | 5 | Denso Medio | 195 | 0.6462 |
| YOLO Treinado | VAE (2D) | All | 5 | Denso Pequeno | 24 | 0.2500 |
| YOLO Treinado | VAE (2D) | All | 5 | Distribuido Grande | 13 | 0.4615 |
| YOLO Treinado | VAE (2D) | All | 5 | Distribuido Medio | 664 | 0.8645 |
| YOLO Treinado | VAE (2D) | All | 5 | Distribuido Pequeno | 101 | 0.3168 |
| DINOv3 Base | Espaço Original | Novas | 10 | Denso Grande | 2 | 0.0000 |
| DINOv3 Base | Espaço Original | Novas | 10 | Denso Medio | 99 | 0.2828 |
| DINOv3 Base | Espaço Original | Novas | 10 | Denso Pequeno | 18 | 0.0000 |
| DINOv3 Base | Espaço Original | Novas | 10 | Distribuido Grande | 5 | 0.0000 |
| DINOv3 Base | Espaço Original | Novas | 10 | Distribuido Medio | 540 | 0.9611 |
| DINOv3 Base | Espaço Original | Novas | 10 | Distribuido Pequeno | 69 | 0.1159 |
| DINOv3 Base | Espaço Original | Novas | 5 | Denso Grande | 2 | 0.0000 |
| DINOv3 Base | Espaço Original | Novas | 5 | Denso Medio | 99 | 0.3939 |
| DINOv3 Base | Espaço Original | Novas | 5 | Denso Pequeno | 18 | 0.0556 |
| DINOv3 Base | Espaço Original | Novas | 5 | Distribuido Grande | 5 | 0.0000 |
| DINOv3 Base | Espaço Original | Novas | 5 | Distribuido Medio | 540 | 0.9444 |
| DINOv3 Base | Espaço Original | Novas | 5 | Distribuido Pequeno | 69 | 0.2174 |
| DINOv3 Base | Espaço Original | All | 10 | Denso Grande | 13 | 0.0000 |
| DINOv3 Base | Espaço Original | All | 10 | Denso Medio | 195 | 0.6513 |
| DINOv3 Base | Espaço Original | All | 10 | Denso Pequeno | 24 | 0.1250 |
| DINOv3 Base | Espaço Original | All | 10 | Distribuido Grande | 13 | 0.0000 |
| DINOv3 Base | Espaço Original | All | 10 | Distribuido Medio | 664 | 0.9503 |
| DINOv3 Base | Espaço Original | All | 10 | Distribuido Pequeno | 101 | 0.2178 |
| DINOv3 Base | Espaço Original | All | 5 | Denso Grande | 13 | 0.0769 |
| DINOv3 Base | Espaço Original | All | 5 | Denso Medio | 195 | 0.6462 |
| DINOv3 Base | Espaço Original | All | 5 | Denso Pequeno | 24 | 0.3750 |
| DINOv3 Base | Espaço Original | All | 5 | Distribuido Grande | 13 | 0.3077 |
| DINOv3 Base | Espaço Original | All | 5 | Distribuido Medio | 664 | 0.9187 |
| DINOv3 Base | Espaço Original | All | 5 | Distribuido Pequeno | 101 | 0.3663 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Denso Grande | 2 | 0.0000 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Denso Medio | 99 | 0.2727 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Denso Pequeno | 18 | 0.0000 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Distribuido Grande | 5 | 0.0000 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Distribuido Medio | 540 | 0.9500 |
| DINOv3 Base | VAE (2D) | Novas | 10 | Distribuido Pequeno | 69 | 0.0870 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Denso Grande | 2 | 0.0000 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Denso Medio | 99 | 0.4040 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Denso Pequeno | 18 | 0.0556 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Distribuido Grande | 5 | 0.0000 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Distribuido Medio | 540 | 0.9037 |
| DINOv3 Base | VAE (2D) | Novas | 5 | Distribuido Pequeno | 69 | 0.0870 |
| DINOv3 Base | VAE (2D) | All | 10 | Denso Grande | 13 | 0.0000 |
| DINOv3 Base | VAE (2D) | All | 10 | Denso Medio | 195 | 0.6051 |
| DINOv3 Base | VAE (2D) | All | 10 | Denso Pequeno | 24 | 0.0417 |
| DINOv3 Base | VAE (2D) | All | 10 | Distribuido Grande | 13 | 0.2308 |
| DINOv3 Base | VAE (2D) | All | 10 | Distribuido Medio | 664 | 0.9292 |
| DINOv3 Base | VAE (2D) | All | 10 | Distribuido Pequeno | 101 | 0.1485 |
| DINOv3 Base | VAE (2D) | All | 5 | Denso Grande | 13 | 0.0000 |
| DINOv3 Base | VAE (2D) | All | 5 | Denso Medio | 195 | 0.5795 |
| DINOv3 Base | VAE (2D) | All | 5 | Denso Pequeno | 24 | 0.3750 |
| DINOv3 Base | VAE (2D) | All | 5 | Distribuido Grande | 13 | 0.3077 |
| DINOv3 Base | VAE (2D) | All | 5 | Distribuido Medio | 664 | 0.8916 |
| DINOv3 Base | VAE (2D) | All | 5 | Distribuido Pequeno | 101 | 0.3267 |

## 10. [Suplementar] Sensibilidade a β no VAE (DINOv3 Base, Seed 42)
| Modelo | Seed | beta | Silhouette Classe (Novas) | Silhouette Classe (All) | kNN Bal. Acc. Classe (Novas) | kNN Bal. Acc. Classe (All) | KL Total | KL(z1) | KL(z2) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DINOv3 Base | 42 | 1.0000 | -0.1724 | -0.1666 | 0.2184 | 0.3261 | 11.1455 | 5.7752 | 5.3703 |
| DINOv3 Base | 42 | 10.0000 | -0.1943 | -0.1729 | 0.2206 | 0.3295 | 4.8724 | 2.4559 | 2.4164 |
| DINOv3 Base | 42 | 100.0000 | -0.1451 | -0.1975 | 0.1918 | 0.3081 | 1.0997 | 0.4583 | 0.6413 |

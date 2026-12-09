# Amazon Sales Dataset: base tratada

Arquivos de dados usados pelo dashboard Power BI do projeto [Amazon Product Performance & Customer Insights](https://github.com/apcondessa/Analise_Amazon_fase_4_Fiap) (Tech Challenge Fase 4, Pós-Tech em Data Analytics, FIAP). O Power BI lê os arquivos direto deste repositório pela URL `raw.githubusercontent.com`.

| Arquivo | Linhas | Conteúdo |
|---|---|---|
| `raw_amazon.csv` | 1.465 | Base original do [Amazon Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset) |
| `amazon_tratado.csv` | 1.351 | Produtos únicos tratados: preços e percentuais limpos, categorias separadas, faixas de preço e desconto |
| `produtos_tratados.csv` | 1.351 | Versão enxuta da base de produtos (22 colunas) |
| `palavras_grupos.csv` | 608 | Palavras das avaliações: % entre bem e mal avaliados |
| `palavras_por_categoria.csv` | 1.009 | O mesmo, por categoria |
| `temas_grupos.csv` | 8 | Temas citados nas avaliações por grupo de nota |

O tratamento está no notebook do projeto principal: [`TECH_CHALLENGE__FASE_4_AMAZON.ipynb`](https://github.com/apcondessa/Analise_Amazon_fase_4_Fiap/blob/main/notebooks/TECH_CHALLENGE__FASE_4_AMAZON.ipynb).

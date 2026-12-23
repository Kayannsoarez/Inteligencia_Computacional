# Inteligencia_Computacional
Repositório da disciplina **TI0077 - Inteligência Computacional Aplicada**, com os homeworks feitos em Python no Jupyter Notebook.

## Dados de Qualidade da Água
Os três homeworks usam o arquivo [waterquality.csv](waterquality.csv), com parâmetros de qualidade da água de diferentes rios da Índia. São 534 pontos de coleta e 8 parâmetros, e cada parâmetro é o valor médio medido ao longo de um período de tempo.

## Parâmetros de Qualidade da Água
* Station Code: Código único para cada lugar.
* Locations: Nome do rio e para onde flui.
* State: O Estado em que o rio está fluindo.
* Temp: Valor médio de temperatura.
* DO: Valor médio de oxigênio dissolvido.
* PH: Valor médio de pH.
* Conductivity: Valor médio de condutividade.
* BOD: Valor médio da demanda bioquímica de oxigênio.
* NITRATE_N_NITRITE_N: Valor médio de nitrato-n e nitrito-n.
* FECAL_COLIFORM: Valor médio de coliformes fecais.
* TOTAL_COLIFORM: Valor médio de coliformes totais.

## Homeworks

| Homework | Descrição | Dados analisados |
|---|---|---|
| [HW1 - Análise de dados](HW1/ICA_HW1.ipynb) | Histogramas, média, desvio padrão, assimetria, correlação e PCA | Os 8 parâmetros da água, comparados entre 18 estados da Índia |
| [HW2 - Modelos de regressão](HW2/ICA_HW2.ipynb) | Regressão linear, Ridge, PLS e rede neural | Previsão do BOD a partir dos outros 7 parâmetros |
| [HW3 - Modelos de classificação](HW3/ICA_HW3.ipynb) | LDA, KNN e SVM | Classificação da água em 3 classes, definidas pelo oxigênio dissolvido (DO), a partir dos outros 7 parâmetros |

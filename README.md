# Análise Preditiva com Python

Este repositório reúne atividades e estudos de **Análise Preditiva** desenvolvidos em Python, utilizando notebooks Jupyter para explorar dados, ajustar modelos estatísticos e avaliar previsões.

Os materiais abordam regressão linear, análise de dados urbanos e previsão de séries temporais, combinando exploração, visualização, modelagem e interpretação dos resultados.

## Projetos em Destaque

| Projeto | Tema | Entregáveis |
| --- | --- | --- |
| Regressão Linear | Estudo de relações entre variáveis do conjunto Auto MPG, com comparação de modelos simples e múltiplos. | [Notebook](Atividade%20Regressão/RegressaoLinear.ipynb) |
| Séries Temporais | Previsão do número de aluguéis de bicicletas com médias móveis, decomposição, testes de estacionariedade, SARIMA e SARIMAX. | [Notebook](Atividade%20Séries%20Temporais/Exercicio_Semana12_Series_Temporais_Aluno.ipynb) · [Base](Atividade%20Séries%20Temporais/bike_day.csv) |
| Análise de Uber | Investigação dos fatores associados ao tempo de espera do UberX em distritos de São Paulo. | [Notebook](Atividade%20Uber/Atividade_Semana07_Uber.ipynb) · [Relatório PDF](Atividade%20Uber/Relatorio_Uber_Semana07.pdf) · [Base](Atividade%20Uber/uber_analise_20181003.csv) |

## Conteúdos Abordados

- Regressão linear simples e múltipla
- Comparação de modelos estatísticos
- Avaliação de modelos com MAE, RMSE e R²
- Análise exploratória e visualização de dados
- Séries temporais e médias móveis
- Decomposição sazonal com STL
- Testes ADF e KPSS
- Funções de autocorrelação e autocorrelação parcial
- Modelos Holt-Winters, ARIMA, SARIMA e SARIMAX
- Variáveis exógenas e informações climáticas
- Multicolinearidade e VIF
- Seleção de variáveis e comparação por AIC
- Análise de resíduos e diagnóstico de modelos
- Regressão aplicada à acessibilidade urbana

## Descrição das Atividades

### Regressão Linear

O notebook `RegressaoLinear.ipynb` trabalha o conjunto **Auto MPG**, analisando o consumo dos veículos a partir de variáveis como peso, potência e cilindrada.

São comparados modelos de regressão simples e múltipla, utilizando `statsmodels` e `scikit-learn`. A atividade também aborda divisão entre treino e teste, interpretação dos coeficientes, análise de resíduos e métricas como MAE, RMSE e R².

### Séries Temporais

O notebook de séries temporais utiliza o **Bike Sharing Dataset**, com dados diários de aluguéis de bicicletas entre 2011 e 2012.

A análise inclui comportamento da série, médias móveis, sazonalidade semanal, decomposição STL, estacionariedade, ACF, PACF e previsão para períodos de teste de 28 dias. Também são comparados modelos Holt-Winters, SARIMA e SARIMAX, com e sem variáveis climáticas.

### Análise de Uber

O notebook de Uber analisa o tempo médio de espera do UberX em 96 distritos de São Paulo.

A atividade investiga quais características urbanas e socioeconômicas estão associadas ao tempo de espera, incluindo área, densidade populacional, transporte público e indicadores sociais. São trabalhados regressão múltipla, multicolinearidade, VIF, seleção de variáveis, AIC, bootstrap, pontos influentes e análise de resíduos.

O relatório em PDF apresenta a análise e as principais interpretações dos resultados.

## Estrutura do Repositório

```text
.
├── Atividade Regressão/
│   └── RegressaoLinear.ipynb
├── Atividade Séries Temporais/
│   ├── bike_day.csv
│   └── Exercicio_Semana12_Series_Temporais_Aluno.ipynb
└── Atividade Uber/
    ├── Atividade_Semana07_Uber.ipynb
    ├── Relatorio_Uber_Semana07.pdf
    └── uber_analise_20181003.csv
```

## Bases de Dados

As bases utilizadas nas atividades estão incluídas no repositório:

- `bike_day.csv`: dados diários de aluguéis de bicicletas usados na atividade de séries temporais.
- `uber_analise_20181003.csv`: dados de tempo de espera do UberX e características dos distritos de São Paulo.

O notebook de regressão carrega o conjunto Auto MPG por meio de uma URL no próprio código. Portanto, essa atividade depende de acesso à internet no momento da execução, caso os dados ainda não estejam disponíveis no ambiente local.

## Como Executar

É necessário ter Python e Jupyter Notebook ou JupyterLab instalados.

Instale as principais bibliotecas utilizadas:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
```

Depois, abra o notebook desejado no Jupyter e execute as células na ordem apresentada. Os arquivos CSV devem permanecer nas respectivas pastas para que os notebooks consigam carregá-los.

## Tecnologias Utilizadas

- **Linguagem:** Python
- **Ambiente:** Jupyter Notebook
- **Manipulação de dados:** pandas e NumPy
- **Visualização:** Matplotlib e Seaborn
- **Modelagem estatística:** statsmodels
- **Aprendizado de máquina:** scikit-learn
- **Análise numérica:** SciPy

## Objetivo

Este repositório tem como objetivo organizar estudos de Análise Preditiva, registrando o uso de técnicas estatísticas e de aprendizado de máquina para compreender relações entre variáveis, analisar fenômenos urbanos e produzir previsões a partir de dados históricos.

## Autoria

Desenvolvido como parte dos estudos de Análise Preditiva.

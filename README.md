# Previsão da Velocidade do Vento com Machine Learning

## Sobre o projeto

Este projeto foi desenvolvido como parte de um trabalho da disciplina de Introdução à Ciência de Dados e tem como objetivo aplicar técnicas de análise de dados e Machine Learning para prever a velocidade do vento a partir de informações meteorológicas.

O trabalho utiliza um conjunto de dados com registros diários de condições climáticas entre janeiro de 1961 e dezembro de 1978. A partir dessas informações, são realizados o pré-processamento dos dados, a criação de variáveis temporais, o treinamento de diferentes modelos preditivos e a avaliação de seus resultados.

Além da comparação entre os modelos, são utilizadas técnicas de Explainable AI (XAI) para compreender quais variáveis possuem maior influência nas previsões.

## Base de dados

O conjunto de dados utilizado foi disponibilizado no Kaggle:

- **Dataset:** [Wind Speed Prediction](https://www.kaggle.com/datasets/fedesoriano/wind-speed-prediction-dataset)
- **Período:** Janeiro de 1961 a dezembro de 1978.
- **Quantidade de registros:** 6.574 observações diárias.
- **Variável-alvo:** `WIND` — velocidade do vento, medida em nós (knots).

Entre as variáveis utilizadas estão:

| Variável | Descrição |
|---|---|
| `WIND` | Velocidade do vento |
| `T.MAX` | Temperatura máxima |
| `T.MIN` | Temperatura mínima |
| `RAIN` | Quantidade de chuva |
| `T.MIN.G` | Temperatura mínima do solo |

Também foram consideradas informações históricas da velocidade do vento, por meio da criação de variáveis defasadas (*lags*), permitindo que os modelos utilizem observações anteriores para realizar previsões.

## Tecnologias e bibliotecas

As principais ferramentas utilizadas no desenvolvimento foram:

- **Python:** linguagem de programação.
- **Pandas e NumPy:** manipulação e análise dos dados.
- **Scikit-learn:** pré-processamento, treinamento e avaliação dos modelos.
- **XGBoost:** implementação de modelo baseado em gradient boosting.
- **Optuna:** otimização de hiperparâmetros.
- **SHAP e LIME:** interpretação e explicabilidade das previsões.
- **Matplotlib:** visualização dos dados e resultados.

## Etapas do desenvolvimento

### 1. Análise e pré-processamento dos dados

Inicialmente, foi realizada a exploração do conjunto de dados, buscando compreender suas características e identificar possíveis problemas que poderiam afetar o treinamento dos modelos.

O pré-processamento incluiu a preparação das variáveis e a aplicação do `RobustScaler`, técnica de normalização que utiliza estatísticas robustas a valores extremos.

### 2. Criação de variáveis temporais

Foram criadas variáveis defasadas (*lags*) a partir dos registros anteriores de velocidade do vento.

Essa abordagem permite considerar o comportamento histórico da variável-alvo, algo importante em problemas que envolvem dados organizados ao longo do tempo.

### 3. Treinamento dos modelos

Foram utilizados e comparados diferentes algoritmos de regressão:

- Regressão Linear;
- Ridge Regression;
- Lasso Regression;
- Random Forest;
- XGBoost.

### 4. Validação e avaliação

Como os dados possuem uma ordem cronológica, foi utilizada a técnica `TimeSeriesSplit`, com cinco divisões, para realizar a validação dos modelos respeitando a sequência temporal das observações.

O desempenho foi avaliado por meio das seguintes métricas:

- **MAE (Mean Absolute Error):** calcula o erro absoluto médio das previsões.
- **MSE (Mean Squared Error):** calcula a média dos erros quadráticos.
- **R² (Coeficiente de Determinação):** indica quanto da variação da variável-alvo é explicada pelo modelo.

### 5. Otimização de hiperparâmetros

Também foi utilizada a biblioteca Optuna para explorar diferentes configurações dos modelos e buscar combinações de hiperparâmetros que proporcionassem melhores resultados.

### 6. Explicabilidade dos modelos

Por fim, foram aplicadas as técnicas SHAP e LIME, com o objetivo de compreender como as variáveis utilizadas influenciam as previsões.

Essa etapa permite analisar a importância das características e entender melhor o comportamento dos modelos, indo além da comparação baseada apenas nas métricas de desempenho.

## Resultados

A tabela abaixo apresenta a comparação entre os modelos de Machine Learning,
considerando duas configurações: com utilização de variáveis defasadas (Lags)
e sem a utilização dessas variáveis.

| Modelo | Lags | MAE | RMSE | R² |
|---|:---:|---:|---:|---:|
| Random Forest | Sim | 2.9750 | 3.8029 | 0.4141 |
| XGBoost | Sim | 3.0620 | 3.9220 | 0.3768 |
| Ridge | Sim | 2.9752 | 3.8270 | 0.4066 |
| Regressão Linear | Sim | 2.9766 | 3.8310 | 0.4054 |
| Lasso | Sim | 3.0324 | 3.8674 | 0.3940 |
| Random Forest | Não | 3.5852 | 4.5388 | 0.1652 |
| XGBoost | Não | 3.6471 | 4.6228 | 0.1340 |
| Ridge | Não | 3.6076 | 4.5873 | 0.1472 |
| Regressão Linear | Não | 3.6138 | 4.5950 | 0.1444 |
| Lasso | Não | 3.6101 | 4.5941 | 0.1447 |

## Objetivo de aprendizado

O desenvolvimento deste projeto proporcionou a aplicação prática de conceitos de Ciência de Dados, incluindo:

- Análise exploratória e preparação de dados;
- Engenharia de atributos (*Feature Engineering*);
- Modelos de regressão;
- Validação de modelos para séries temporais;
- Otimização de hiperparâmetros;
- Avaliação de desempenho;
- Inteligência Artificial Explicável (XAI).

---

**Projeto acadêmico — Introdução à Ciência de Dados.**

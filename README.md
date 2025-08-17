# Previsão de Churn de Clientes

## Propósito do Projeto

O principal objetivo deste projeto é construir modelos preditivos para identificar clientes com maior probabilidade de cancelar seus serviços (churn). A análise visa entender os fatores que levam à evasão de clientes e utilizar esse conhecimento para prever quais clientes estão em risco, permitindo que a empresa tome ações proativas para retê-los.

## Estrutura do Projeto

O projeto está organizado da seguinte forma:

-   `notebook_principal.ipynb`: O notebook principal que contém todo o código para a análise exploratória, pré-processamento dos dados, modelagem e avaliação.
-   `dados_tratados.csv`: O arquivo CSV contendo os dados já tratados e prontos para serem utilizados no notebook.

## Preparação dos Dados

O processo de preparação dos dados envolveu as seguintes etapas:

1.  **Carregamento dos Dados:** Os dados foram carregados do arquivo `dados_tratados.csv` utilizando a biblioteca pandas.
2.  **Remoção de Colunas Irrelevantes:** Colunas como `customerID` e `gender` foram removidas por não serem consideradas relevantes para o modelo preditivo, com base em análises anteriores e recomendações. Colunas redundantes como `Charges.Total` e `PhoneService` também foram removidas.
3.  **Classificação e Codificação de Variáveis:**
    -   Variáveis booleanas (`Churn`, `Partner`, `Dependents`, `PaperlessBilling`) foram convertidas para valores binários (0 e 1).
    -   Variáveis categóricas nominais com mais de duas categorias (`MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`, `Contract`, `PaymentMethod`) foram codificadas usando One-Hot Encoding para transformá-las em um formato numérico compreensível pelos modelos.
4.  **Tratamento de Valores Ausentes:** Linhas com valores nulos na variável alvo (`Churn`) foram removidas para garantir a integridade do conjunto de dados para modelagem.
5.  **Balanceamento de Classes:** Devido ao desbalanceamento significativo na variável alvo (`Churn`), a técnica SMOTE (Synthetic Minority Over-sampling Technique) foi aplicada no conjunto de treino para criar instâncias sintéticas da classe minoritária (`Churn = 1`) e equilibrar as classes.
6.  **Normalização/Padronização:** Os dados numéricos no conjunto de treino e teste (`tenure`, `Charges.Monthly` e as variáveis codificadas) foram padronizados utilizando `StandardScaler`. Esta etapa é crucial para modelos baseados em distância, como Regressão Logística, KNN, SVM e Redes Neurais.

## Modelagem Preditiva

Foram construídos e avaliados dois modelos para prever a evasão de clientes:

1.  **Regressão Logística:** Escolhido por ser um modelo linear simples e interpretável, que se beneficia da padronização dos dados. Ele fornece insights sobre a direção e magnitude da relação entre as variáveis preditoras e a probabilidade de churn através de seus coeficientes.
2.  **Random Forest:** Um modelo baseado em árvores que não requer padronização e é robusto a outliers. Ele é capaz de capturar relações não lineares e interações entre variáveis.

Ambos os modelos foram treinados no conjunto de dados reamostrado (com SMOTE) para mitigar o impacto do desbalanceamento de classes.

## Avaliação e Comparação de Modelos

Os modelos foram avaliados utilizando as seguintes métricas no conjunto de teste:

-   Acurácia
-   Precisão
-   Recall
-   F1-score
-   Matriz de Confusão

Uma tabela comparativa dos resultados foi gerada para facilitar a análise do desempenho de cada modelo, com foco especial na capacidade de identificar corretamente a classe minoritária (clientes que evadiram).

A análise da importância das variáveis para cada modelo também foi realizada, utilizando os coeficientes para a Regressão Logística e a importância de features para o Random Forest.

## Análise Exploratória de Dados (EDA) e Insights

Durante a análise, foram obtidos diversos insights, incluindo:

-   **Proporção de Churn:** A base de dados apresenta um desbalanceamento significativo, com a maioria dos clientes não apresentando churn.
-   **Correlação:** A matriz de correlação revelou relacionamentos entre as variáveis, destacando algumas com maior correlação com o churn.
-   **Tempo de Contrato vs. Churn:** Clientes com menor tempo de contrato apresentam maior tendência a evadir, como visualizado em box plots.
-   **Gasto Mensal vs. Churn:** Clientes com gastos mensais mais altos, especialmente aqueles com internet de fibra ótica, tendem a ter uma taxa de churn maior.
-   **Importância das Variáveis:** Variáveis como `tenure`, `Charges.Monthly`, tipo de serviço de internet (`InternetService_Fiber optic`) e tipo de contrato (`Contract_Two year`, `Contract_One year`) se destacaram como importantes preditores de churn em ambos os modelos.

## Como Executar o Notebook

Para executar o notebook e reproduzir a análise, siga os passos abaixo:

1. Baixe este repositório para sua máquina local
2. Faça o upload para o Jupyter Notebook ou Google Colab
3. Execute-o utilizando o atalho Ctrl + F9

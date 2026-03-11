🎯 Objetivo do Projeto

Este projeto tem como objetivo identificar clientes com maior risco de evasão (churn), utilizando modelos preditivos para:

Antecipar cancelamentos de serviços

Implementar estratégias de retenção proativas

Melhorar receita recorrente e previsibilidade do negócio

🗂 Estrutura do Projeto

data

dados_normalizados_ml.csv

model

modelo_rfb.pkl

notebook

TelecomX_Analise_Evasão_e_Clientes.ipynb

🛠 Metodologia

Pré-processamento dos dados

Tratamento de valores nulos (SimpleImputer)

Encoding de variáveis categóricas (OneHotEncoder)

Normalização de variáveis numéricas (StandardScaler)

Divisão treino/teste com train_test_split(stratify=y)

Modelagem

Modelos utilizados:

Random Forest Classifier

K-Nearest Neighbors (KNN)

Hiperparâmetros otimizados via GridSearchCV

Avaliação com cross-validation (StratifiedKFold)

Avaliação

Métricas: Accuracy, Precision, Recall, F1-score

Interpretabilidade

Feature Importance (Random Forest)

Identificação das variáveis que mais impactam a evasão

📈 Principais Resultados

Top features de influência na evasão:

tipo_contrato_mensal (maior risco de churn)

tipo_contrato_bienal

tempo_permanencia (quanto maior, menor o risco)

tipo_internet_fibra_optica

cobranca_mensal

Insights estratégicos:

Clientes novos e com contratos mensais têm maior risco → foco em onboarding e retenção inicial

Cobranças mensais e métodos de pagamento específicos impactam churn → oferecer flexibilidade

Primeiros 6 meses críticos → campanhas de fidelização neste período

🛠 Como Rodar o Projeto

Clonar o repositório:

git clone https://github.com/Lucas-matrixx/TelecomX-_Parte2_Prevendo_Churn.git

Instruções de instalação

✔️ 1. Crie (ou ative) seu ambiente virtual no terminal seguindo uma das opções abaixo:

Windows - com Git bash

python -m venv venv

source ./venv/Scripts/activate

Windows - com PowerSheel

python -m venv venv

venv\Scripts\Activate.ps1

Linux/Mac

python3 -m venv venv

source venv/bin/activate

✔️ 2. Instale as dependências do requirements.txt

Com o ambiente ativo:

pip install -r requirements.txt

📊 Visualizações

Taxa de evasão por tipo de contrato e faixa de permanência alt text

Matriz de correlação alt text

Feature Importance do Random Forest alt text

📌 Tecnologias Utilizadas

Python 3.11+

Bibliotecas: pandas, numpy, scikit-learn, seaborn, matplotlib

💡 Conclusão
O modelo Random Forest permitiu identificar os fatores mais críticos de churn e direcionar estratégias de retenção. Foco nos primeiros meses, tipo de contrato e tempo de permanência é essencial para reduzir a evasão e aumentar a fidelidade do cliente.

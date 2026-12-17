# Análise exploratória de compras da H&M

Desafio técnico para a vaga de **Estagiário em Ciência de Dados na Aquila**.  
Candidato: Gabriel Lins Alves do Nascimento

## Contexto e pergunta de negócio

A base da H&M reúne um catálogo de 105,5 mil artigos, um cadastro de 1,37 milhão de clientes e 31,8 milhões de registros de itens comprados entre setembro de 2018 e setembro de 2020.

De junho a agosto, o canal 2 concentrou a maior parcela da queda no volume de compras tanto em 2019 quanto em 2020. A análise partiu desse padrão para responder à pergunta **quais tipos de produto mais perderam participação no total de itens comprados nesse canal entre junho e agosto de cada ano?**

## O que foi feito

| Notebook | Descrição |
| --- | --- |
| [00 · Preparação dos dados](notebooks/00_data_preparation.ipynb) | Conversão dos CSVs para Parquet com DuckDB e conferência dos arquivos gerados em `data/processed/`. |
| [01 · Compreensão da base](notebooks/01_data_understanding.ipynb) | Inspeção das tabelas de artigos, clientes e compras, com verificação das chaves, dos valores ausentes e do período coberto. |
| [02 · Análise exploratória](notebooks/02_exploratory_analysis.ipynb) | Comparação do volume mensal por canal e da participação dos tipos de produto no canal 2 entre junho e agosto de 2019 e 2020. Inclui a análise de registros repetidos e do comportamento dos compradores de shorts. |

## Como executar

1. Acesse a [base da H&M no Kaggle](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data), aceite as regras da competição e coloque os três CSVs extraídos em `data/raw/`.

   ```text
   data/raw/
   ├── articles.csv
   ├── customers.csv
   └── transactions_train.csv
   ```

2. Na raiz do repositório, crie o ambiente e abra o JupyterLab. O projeto foi executado em Linux com Python 3.14.4.

   ```sh
   python3.14 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   jupyter lab notebooks/
   ```

3. No JupyterLab, selecione o kernel do ambiente virtual e execute todas as células de cada notebook na ordem **00 → 01 → 02**.

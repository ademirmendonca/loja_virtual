Análise exploratória de dados - Loja virtual (com Python/Pyspark)

Este projeto, tem como objetivo explorar dados (fictícios) gerados neste mesmo projeto como parte da geração dos dados, estamos utilizando o biblioteca "faker" do Python.

--------------------------
# Tecnologias utilizadas:
Python 3.9.20
Spark 3.5.1
Faker (para geração de dados fictícios)
Jupyter Notebook / VS Code

---------------------------

# Objetivos do projeto
- Gerar dados fictícios de clientes, produtos e vendas.
- Realizar análises exploratórias com PySpark.
- Exercitar consultas e transformações em DataFrames distribuídos.
- Simular cenários de negócio de uma loja virtual.

----------------------------
Atualmente, os dados estão sendo gerados em seu formato "parquet".

---------------------------
Estrutura do projeto
loja_virtual
|
├── analises
├── base_final
│   ├── clientes
│   ├── produtos
│   └── vendas
├── notebook_gerar_dados_fontes
│   ├── clientes.ipynb
│   ├── produtos.ipynb
│   └── vendas.ipynb
└── readme.md
# trabalho_probabilidade
Análise de Ataques Cibernéticos – Estatística, Teorema de Bayes e Classificação

Projeto da disciplina Análise de Dados e Probabilidade. O trabalho trata, explora e modela um dataset de incidentes de ataques cibernéticos, calcula probabilidades com o Teorema de Bayes implementado manualmente, compara o resultado com dois algoritmos de classificação e apresenta tudo em um dashboard interativo no Power BI.
Equipe: Júlia da Silva Oliveira e Flávia Martins Rodrigues

## Pergunta investigada
Dado o tipo de ataque, o setor atingido, o país, o nível de impacto e a quantidade de sistemas afetados, qual a probabilidade de um novo incidente ter gravidade **Low, Medium, High ou Critical**?

- **Variável alvo:** `Severity` (Low, Medium, High, Critical)
- **Preditores:** `Attack_Type`, `Target_Industry`, `Location`, `Impact_Category`, `Systems_Level`

  ## Dataset

- **Fonte original:** (https://www.kaggle.com/datasets/kavindutissera/cyber-attacks-dataset)
- **Arquivo:** `cyber_attacks_dataset.csv` (10.000 registros, 8 atributos, período 2015–2024)
- Colunas originais: `Attack_ID`, `Attack_Type`, `Target_Industry`, `Location`, `Date`, `Severity`, `Damage_Estimate(USD)`, `Affected_Systems`

  ## Estrutura do repositório
├── README.md
├── data/
│   └── cyber_attacks_dataset.csv          # dataset original
├── notebooks/
│   └── projeto_cyber_attacks.ipynb        # tratamento, EDA, Bayes e classificadores
├── saidas_powerbi/                        # gerado pelo notebook
│   ├── dados_tratados.csv
│   ├── cenarios_probabilidades.csv
│   ├── metricas.csv
│   ├── matriz_confusao.csv
│   ├── bayes_priori.csv
│   └── bayes_verossimilhancas.csv
├── dashboard/
│   └── Dashboard_cibersec.pbix            # dashboard Power BI
└── docs/
    └── relatorio_tecnico.pdf

## Como executar
1. Instale as dependências:
   bash
   pip install -r requirements.txt
2. Coloque `cyber_attacks_dataset.csv` na mesma pasta do notebook (ou ajuste o caminho no `pd.read_csv`).
3. Abra `projeto_cyber_attacks.ipynb` (Jupyter ou Google Colab) e execute todas as células.
4. A pasta `saidas_powerbi/` será criada com os 6 arquivos usados pelo dashboard.

## O que o notebook faz
| Etapa | Descrição |
| 1. Tratamento | Padronização de texto, conversão de tipos, valores ausentes, duplicatas e registros inconsistentes |
| 2. Engenharia de atributos | Ano, mês e trimestre; dano por sistema; índice de risco; categorias de impacto; níveis de sistemas; padronização z-score; log |
| 3. Outliers | Detecção por IQR e winsorização em colunas `*_Capped` |
| 4. EDA | Distribuições, correlações e teste qui-quadrado entre cada atributo e o alvo |
| 5. Teorema de Bayes | Classe `BayesManual`: priori, verossimilhança com suavização de Laplace, evidência e posteriori; conferência com `CategoricalNB` |
| 6. Classificadores | Regressão Logística e Random Forest, com acurácia, precisão, recall, F1, matriz de confusão e validação cruzada de 5 folds |
| 7. Exportação | Gera as tabelas para o Power BI |

### Teorema de Bayes
P(C | X) = P(C) · P(X | C) / P(X)        com        P(X | C) ≈ Π P(xᵢ | C)
- P(C): frequência de cada classe no treino
- P(xᵢ | C): frequência de cada valor do atributo dentro da classe (Laplace, alfa = 1)
- P(X): soma dos numeradores, que normaliza as posteriores para somarem 1

Atenção: `Severity_Score` e `Risk_Index` derivam do alvo e por isso **não** são usados como preditores (evitam vazamento de dados).

## Dashboard (Power BI)

| Página | Conteúdo |
| 1. Visão geral | Indicadores, dano por indústria, categorias de impacto, evolução mensal e anual |
| 2. EDA | Matriz indústria × gravidade, dispersão por país, distribuições e outliers |
| 3. Classificação probabilística | Segmentações para o usuário informar os atributos; priori, verossimilhanças e posteriori do Bayes; probabilidades dos três métodos lado a lado; classe prevista por cada método; métricas e matrizes de confusão |

### Como abrir no Power BI
1. Abra `Dashboard_cibersec.pbix`.
2. Se pedir, atualize os caminhos das fontes em **Transformar dados → Configurações da fonte de dados**, apontando para os arquivos de `saidas_powerbi/`.
3. As colunas decimais devem ser lidas com a localidade **Inglês (Estados Unidos)**, caso contrário valores como `0.2764` aparecem com milhares.

**Observação:** o Power BI não treina modelos. As probabilidades dos três métodos para todas as combinações de atributos (10 × 10 × 10 × 3 × 3 = 9.000 cenários) foram **pré-calculadas no Python** e importadas em `cenarios_probabilidades.csv`. As medidas DAX do Bayes recalculam o teorema a partir das tabelas de priori e verossimilhança.

## Resultados
Desempenho no conjunto de teste (2.000 registros):
| Método | Acurácia | Precisão (macro) | Recall (macro) | F1 (macro) |
|---|---|---|---|---|
| Bayes (manual) | 0,2535 | 0,2557 | 0,2528 | 0,2519 |
| Regressão Logística | 0,2485 | 0,2505 | 0,2477 | 0,2467 |
| Random Forest | 0,2500 | 0,2500 | 0,2487 | 0,2453 |
| Baseline (classe majoritária) | 0,2560 | – | – | – |

Principais conclusões:

- Os três métodos ficam em cerca de 25%, o nível esperado de um palpite aleatório entre 4 classes balanceadas.
- O teste qui-quadrado não indicou associação significativa entre nenhum atributo e a gravidade (p entre 0,05 e 0,93).
- As posteriores do Bayes ficam próximas das prioris, ou seja, os atributos disponíveis quase não alteram a crença inicial.

## Limitações

- As distribuições uniformes e a independência entre as variáveis sugerem que o dataset pode ser sintético; confirmar a origem antes de generalizar conclusões.
- Poucos preditores e hipótese de independência condicional do Naive Bayes.
- Discretização de dano e sistemas afetados faz perder informação.

## Uso de IA generativa

Este projeto contou com apoio do **Claude (Anthropic)** em código, depuração do Power BI. A declaração completa (o que foi feito, objetivo de aprendizado e dificuldades) está na seção 8 do relatório técnico em `docs/`.


  

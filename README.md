# Análise Exploratória e Auditoria da CEAP (2023) — Python, DuckDB & Looker Studio

Projeto de Análise Exploratória de Dados (EDA), modelagem dimensional (*Star Schema*), auditoria em SQL avançado e *Storytelling* visual sobre os gastos da Cota para o Exercício da Atividade Parlamentar (CEAP) da Câmara dos Deputados em 2023 (~232 mil registros).

## 🎯 Objetivo

O objetivo deste projeto é analisar criticamente os dados da tabela CEAP, no ano de 2023, avaliando gastos, fornecedores, e categorias mais requisitadas pelos deputados listados. Ao entender esses dados, busca-se responder algumas perguntas como: 
- Quem são os top 3 deputados que mais gastaram em cada estado (UF)?
- Existem deputados comprando passagens aéreas muito mais caras que o normal?
- Como foi o acúmulo de gastos (running total) ao longo dos meses para os 5 partidos políticos que mais consumiram a cota?

Para todas as perguntas ou mais detalhes, consulte o relatório técnico, disponível nesse repositório.

Para alcançar esse objetivo, foi construído um pipeline ETL em Python/Pandas, para tratar os dados, realizadas consultas usando SQL para responder as perguntas, e disponibilizado um painel interativo na nuvem via Google Looker Studio, para melhor visualização dos resultados.

## 📊 Painel Interativo
* **Dashboard no Google Looker Studio:** `https://datastudio.google.com/s/hqZz9Vm5TrM`
* *Nota arquitetural:* Para otimizar performance e contornar limitações de relacionamento nativo em uploads de CSV no Looker Studio, foi gerada uma tabela consolidada (*One Big Table / OBT*) via `LEFT JOIN` em DuckDB a partir das 4 tabelas do *Star Schema*.

## 🛠️ Tecnologias e Ferramentas
* **Linguagem & ETL:** Python, Pandas
* **Motor SQL Analítico:** DuckDB (consultas diretas sobre DataFrames em memória)
* **Visualização (BI):** Google Looker Studio 
* **Ambiente:** Google Colab

## 🏗️ Arquitetura de Dados 

Para alcançar o objetivo, o arquivo .csv original foi dividido em 4 tabelas, a saber:

1. **Modelagem Dimensional (Pandas):**
   * **`despesa` (Fato):** Métricas financeiras (`vlrLiquido`, `vlrDocumento`, `vlrGlosa`), atributos temporais (`datEmissao`, `numMes`, `numAno`) e chaves estrangeiras padronizadas com prefixo `FK_`.
   * **`deputado` (Dimensão):** PK `ideCadastro`, `txNomeParlamentar`, `sgUF`, `sgPartido`, `nuLegislatura`.
   * **`categoria` (Dimensão):** PK `idCategoria` (a partir de `numSubCota`), `txtDescricao`.
   * **`fornecedor` (Dimensão):** PK artificial (`idFornecedor`), `txtFornecedor`, `txtCNPJCPF`.
2. **Camada de Consumo (DuckDB → CSV):**
   * Consolidação das 4 tabelas via `LEFT JOIN` preservando todos os registros (incluindo os 855 lançamentos sem `ideCadastro`).
   * Exportação sanitizada em CSV com delimitador `,`, aspas padrão (`QUOTE '"'`) e remoção de quebras de linha internas (`[\r\n]+`) para compatibilidade direta com o parser do Looker Studio, evitando distorções de tipagem numérica.

## 🧠 Principais Decisões de Engenharia e Negócio
* **Estornos (Valores Negativos):** Mantidos na soma de `vlrLiquido` para refletir o gasto líquido real (passagens canceladas/estornadas).
* **Registros sem `ideCadastro` (`-1`):** Mapeados para a chave padrão `-1` em vez de descartados, preservando o valor total da Câmara e permitindo separação explícita de despesas de liderança/institucionais nas análises individuais.

* **Auditoria Multidimensional (filtro inspirado no padrão de projeto *Chain of Responsibility*):** Funil em CTEs que filtra deputados acima da média da Câmara → acima da média por deputado do próprio Estado (`sgUF`) → acima da média por deputado do próprio Partido (`sgPartido`) → acima da média dentro da menor categoria de despesa.

Mais decisões e mais detalhes estão registrados no `relatório técnico`
## 📦 Como Reproduzir o Projeto
1. Baixe o arquivo `Ano-2023.csv` no Portal de Dados Abertos da Câmara dos Deputados.
2. Execute o notebook `AnaliseDeputados.ipynb` no Google Colab em ordem para:
   * Tratar tipos, datas e chaves;
   * Construir as 4 tabelas do *Star Schema*;
   * Rodar as 7 consultas analíticas no DuckDB;
   * Gerar o arquivo `ceap_2023_looker_studio_clean.csv`.
3. Importe o CSV limpo no Google Looker Studio via **Upload de arquivo** (verificando `vlrLiquido` como Número/Moeda e `datEmissao` como Data).
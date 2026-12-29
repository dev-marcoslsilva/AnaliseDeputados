# Relatório Analítico: Raio-X dos Gastos Parlamentares (CEAP 2023)

## Índice
* **1. Resumo**
* **2. Objetivo**
* **3. Etapas do projeto**
* **4. Ferramentas Utilizadas**
* **5. Detalhes das tabelas**
* **6. Perguntas respondidas**
* **7. Escolhas técnicas e justificativas**
* **8. Resultados encontrados**
* **9. Limitações e próximos passos**
* **10. Referências**



## 1. Resumo Executivo
Este relatório apresenta, de um modo formal, a análise dos dados da tabela CEAP, a qual registra movimentações financeiras de todos os deputados brasileiros, no ano de 2023. A tabela totalizou **232.762** registros, com uma soma líquida de aproximadamente **245 milhões**. Esse documento lista e justifica escolhas feitas no desenvolvimento deste, partes importantes para o total entendimento e os resultados que foram encontrados. Utilize o índice disponibilizado para melhor navegação e utilização deste documento. 

## 2. Objetivo

O objetivo deste documento é apresentar os requisitos técnicos e resultados que foram encontrados durante o desenvolvimento da análise dos dados da tabela CEAP, no ano de 2023, e os resultados encontrados, isto é, a análise financeira e comportamental dos gastos da cota parlamentar. 

## 3. Etapas

O desenvolvimento do projeto se deu seguindo as seguintes etapas: 

1. Download do arquivo .csv da tabela CEAP
2. Integração do arquivo via Google Drive
3. Análise exploratória, para descobrir informações como: a média, os quartis, e os tipos e dados efetivamente registrados na fonte
4. Construção de um pipeline, isto é, uma estrutura automatizada para tratar valores nulos, definir chaves primárias e estrangeiras e eliminar valores repetidos dessas, tratar tipos como datas (que originalmente vieram com tipo primitivo `object`).
5. Separação dos dados advindos do pipeline em 4 dataframes diferentes, que viriam a ser as 4 tabelas utilizadas no decorrer do desenvolvimento
6. Importação do DuckDB, a fim de utilizar SQL para responder as perguntas e acompanhar *KPIs* ao longo das 4 tabelas 
7. Exportação das 4 tabelas, como sendo uma só (*OBT* - One Big Table) para o Drive
8. Importação, no Google Looker Studio, da *OBT* para a construção do relatório gráfico
9. Criação do Readme
10. Criação do relatório técnico   

## 4. Ferramentas Utilizadas

### Ferramentas tecnológicas
1. ***Python (Pandas)***
    - Utilizado para a análise exploratória, e construção do pipeline de tratamento de dados. Ferramenta basilar no desenvolvimento do projeto <br>
2. ***Python (DuckDB)***
    - Utilizado para ser o motor SQL onde, após a etapa de tratamento e transformação do dataframe em tabelas, foram escritas as consultas
3. ***SQL***
    - Utilizado para realizar consultas mais avançadas, compostas por ferramentas como *Window functions*, *CTEs* e pesquisas de médio porte
4. ***Google Looker Studio***
    - Utilizado para criar o relatório gráfico
5. ***Google Colab***
    - Utilizado para criar os notebooks na parte de análise dos dados
6. ***Dillinger.io***
    - Utilizado para escrever os documentos finais (Readme e relatório) em formato de texto *Markdown*
7. ***Inteligência Artificial (Gemini)***
    - Utilizado durante todo o desenvolvimento do projeto para: 
        - Gerar as perguntas
        - Revisar a escrita ortográfica dos documentos finais
        - Revisar o artefato final, o relatório gráfico
        - Eliminação de dúvidas
    - É válido destacar que o uso da IA, durante **todo** o projeto, foi revisado e questionado, não sendo acatado imediatamente. Além dessa fonte de pesquisa, outras também foram utilizadas e estão listadas na seção `10` deste documento.  

### Ferramentas intelectuais

1. ***Estatística***
    - Necessária para a análise exploratória dos dados e geração dos gráficos
2. ***Star schema***
    - Paradigma de sistemas OLAP, o qual afirma que todas as tabelas de um banco de dados estão divididas em tabelas dimensões e tabelas fatos, e o único relacionamento ocorre entre tabelas dimensões e tabelas fato, não sendo permitido o relacionamento entre tabelas dimensões ou tabelas fatos. Necessário no projeto para a otimização do uso de joins. 


## 5. Detalhes das tabelas [^3]
[^3]: Valores entre parêntesis representam os nomes originais. 
  ### 5.1 Tabela deputado:
       ideCadastro, 
        txNomeParlamentar, 
        sgUF,
        sgPartido, 
        nuLegislatura
  ### 5.2 Tabela categoria
        idCategoria (numSubCota), 
        txtDescricao
  ### 5.3 Tabela fornecedor
        idFornecedor,
        txtFornecedor,
        txtCNPJCPF
  ### 5.4 Tabela despesa 
      vlrLiquido, 
      datEmissao,
      numMes, 
      numAno, 
      ideDocumento, 
      vlrDocumento,
      vlrGlosa, 
      FK_idCategoria (numSubCota), 
      FK_ideCadastro (ideCadastro), 
      FK_idFornecedor (idFornecedor)

## 6. Perguntas respondidas 
 A execução do projeto se deu através de perguntas geradas com o apoio de Inteligência Artificial e análise exploratória. A seguir, fazem-se conhecidas quais foram as perguntas/KPIs norteadores, bem como alguns exemplos das respostas alcançadas: 

  ### 6.1 Panorama Geral e Top Categorias (Consulta 1)
* **Gasto Total da Câmara:** R$ `[~245 milhões]`
* **Média Mensal por Deputado:** R$ `[~38 mil]`
* **Top 3 Categorias de Despesa:** `[1º DIVULGAÇÃO DA ATIVIDADE PARLAMENTAR. (R$ 96.113.410,86) | 2º PASSAGEM AÉREA - SIGEPA (R$ 43.804.531,17) | 3º LOCAÇÃO OU FRETAMENTO DE VEÍCULOS AUTOMOTORES (R$ 39.205.843,30)]`

### 6.2 Quem são os top 3 deputados que mais gastaram em cada estado (UF)?

* O objetivo dessa consulta é regionalizar os gastos, buscando entender quais estados gastam mais ou menos

Alguns resultados encontrados (O TOP 3 de São Paulo, o estado que mais gastou no país nesse ano):

 * Capitão Augusto (R$ 547.056,95)
 * Cezinha de Madureira (R$ 545.231,54)
 * Tábata Amaral (R$ 529.418,71)

### 6.3 Existem deputados comprando passagens aéreas muito mais caras que o normal?

* O objetivo dessa consulta é captar possíveis outliers de uma categoria muito requisitada

* Hugo Leal (R$ 31.560,30)

### 6.4 Como foi a variação mensal do deputado que mais gastou no ano? [^4]
[^4]: A linha com < NA > representa os valores que foram registrados sem seu respectivo mês na fonte de dados utilizada

* O objetivo dessa consulta é avaliar o comportamento financeiro de um deputado que gastou muito, e comparar ele com o comportamento sazonal dos gastos

`0 	Pompeo de Mattos 	1 	27.407,37 	NaN 	NaN`
`1 	Pompeo de Mattos 	2 	10.683,63 	27.407,37 	-61,01`
`2 	Pompeo de Mattos 	3 	29.772,73 	10.683,63 	178,67`
`3 	Pompeo de Mattos 	4 	24.237,84 	29.772,73 	-18,59` 
`4 	Pompeo de Mattos 	5 	29.023,51 	24.237,84 	19,74`
`5 	Pompeo de Mattos 	6 	53.223,26 	29.023,51 	83,37`
`6 	Pompeo de Mattos 	7 	25.586,89 	53.223,26 	-51,92`
`7 	Pompeo de Mattos 	8 	85.008,48 	25.586,89 	232,23`
`8 	Pompeo de Mattos 	9 	34.449,28 	85.008,48 	-59,47`
`9 	Pompeo de Mattos 	10 	94.578,77 	34.449,28 	174,54`
`10 	Pompeo de Mattos 	11 	108.563,10 	94.578,77 	14,78`
`11 	Pompeo de Mattos 	12 	131.082,65 	108.563,10 	20,74`
`12 	Pompeo de Mattos 	<NA> 	79,24 	131.082,65 	-99,93`


### 6.5 Como foi o acúmulo de gastos (running total) ao longo dos meses para os 5 partidos políticos que mais consumiram a cota?

* O objetivo dessa consulta é avaliar o comportamento sazonal dos gastos, para descobrir onde os gastos se intensificam mais 

`0 	REPUBLICANOS 	1 	1.583.842,19
1 	REPUBLICANOS 	2 	2.941.650,17
2 	REPUBLICANOS 	3 	4.699.452,06
3 	REPUBLICANOS 	4 	6.447.644,80
4 	REPUBLICANOS 	5 	8.296.217,14
5 	REPUBLICANOS 	6 	10.078.439,53
6 	REPUBLICANOS 	7 	11.694.454,28
7 	REPUBLICANOS 	8 	13.952.214,23
8 	REPUBLICANOS 	9 	15.866.408,37
9 	REPUBLICANOS 	10 	17.999.952,49
10 	REPUBLICANOS 	11 	20.107.208,62
11 	REPUBLICANOS 	12 	23.060.898,15`

### 6.6 Quais deputados gastam significativamente mais do que a média dos colegas do seu próprio partido?

* O objetivo dessa consulta é classificar um deputado (através do partido a que ele pertence) e compará-lo com o grupo a que ele pertence. Fundamental para a resposta final

[Orlando Silva 	504.784,09 	PCdoB 	354.201,51]
### 6.7 Quais deputados têm gastos suspeitos ou muito acima da média, inflando gastos públicos?

* O objetivo dessa consulta é reunir todo o conhecimento adquirido pelas outras consultas e classificar quais deputados inflaram os dados

* Para resolver isso, foi definido um funil em forma de outro pipeline, os quais possuem filtros que captam apenas deputados que gastaram mais que a média da câmara, estado, partido e categoria menos requisitada, nessa ordem. A estrutura foi inspirada no padrão de projeto *Chain of Responsibility*

 Carlos Chiodini │ 415655.55999999994 │ MDB     │ SC      │                   610.31 │     308.2233333333333 │

## 7. Escolhas técnicas e justificativas

Esta seção elencará as escolhas necessárias para o desenvolvimento do projeto e quais as justificativas para elas, prezando sempre a Transparência Metodológica. 

### 7.1 Premissas e Tratamento de Dados

Para garantir fidelidade financeira e evitar distorções nas análises, as seguintes decisões de negócio foram adotadas:
* **Estornos (Valores Negativos):** Registros com valores negativos em `vlrLiquido`/`vlrDocumento` (referentes a passagens aéreas não utilizadas e estornadas, conforme documentação oficial) foram **mantidos** para que a soma reflita o gasto líquido real.
    - *Justificativa:* Manter, ao máximo possível, a integridade e a veracidade dos dados. Ignorar essa parcela de valores certamente inflacionaria os dados e prejudicaria o real entendimento semântico
  
* **Registros sem `ideCadastro` (855 linhas):** Em vez de descartar essas linhas e subestimar o gasto total da Câmara, os valores nulos foram mapeados para a chave padrão **`-1`**. *Nota analítica:* nos rankings individuais por parlamentar, o ID `-1` agrupa registros institucionais/de liderança e deve ser interpretado separadamente dos deputados individuais.

  - *Justificativa:* Ignorar os 855 registros seria ignorar 855 gastos que ocorreram, culminando numa possível interpretação equivocada dos números. Novamente, uma escolha que preza pela integridade e veracidade dos dados. 
  
* **Chave da Tabela Fato e Limpeza:** O campo `ideDocumento`, assim como `txtNumero`, foram descartados como identificadores únicos 
    - *Justificativa:* Ambos os campos foram descartados após leitura mais aguçada da documentação oficial, a qual afirma a impossibilidade de ideDocumento servir como chave primária. Além disso, `txtNumero` apresentou valores duplicados, o que o impossibilita de servir como atributo que identifica um registro

* **Campos sem uso imediato:** Colunas auxiliares foram mantidas sem uso na etapa exploratória e podadas na exportação final. Algumas colunas foram mantidas sem uso durante todo o projeto, enquanto outras foram podadas antes da criação das tabelas 
    - *Justificativa:* As colunas que foram mantidas mesmo sem uso são potenciais para serem utilizadas em outros projetos futuros e, por isso, não foram descartadas agora. As outras não foram mantidas porque não se previa sua utilização


* **As 4 tabelas foram exportadas para o looker studio como uma tabela só**
      - *Justificativa:* Esse método tem nome. Se chama *One Big Table* (OBT), E foi optado nesse projeto para evitar problemas de relacionamento no software, que não funciona da mesma forma que um relacionamento em SQL, e para otimizar performance

* **`ideCadastro` e `nuDeputadoId` foram mantidos separados, com ideCadastro sendo PK:**  
      - *Justificativa*: ambos representam entidades/chaves distintas na documentação oficial.

* **Foi gerado um funil para filtrar deputados com os gastos mais expressivos**
      - *Justificativa:* Pegar apenas candidatos cuja média de gastos foi maior que a média da câmara não traz, por si só, expressividade semântica suficiente para determinar se um deputado gastou demais. A mesma ideia é valida para todos os outros filtros. É necessária, portanto, uma combinação de fatores que resultem nos deputados procurados. A ideia é inspirada no padrão de projeto *Chain of Responsibility* (embora na documentação original da GoF, a ideia não é que a mensagem percorra a cadeia toda, a ideia de *handlers* se aplica bem a esse caso). O pipeline nada mais é do que CTEs, que filtram primeiro os deputados com média de gastos maior que a média de gastos da câmara. Dessa tabela, são filtrados os candidatos com média de gastos maior que a média do seu respectivo estado. O mesmo para a tabela dos partidos, cujos candidatos tem uma média maior que a do seu partido. Por fim, seleciona-se a categoria com menor soma de gastos, e seleciona-se definitivamente os deputados que se sobressaem à média de gastos nela. É válido mencionar também uma estrutura de tabelas auxiliares, que irão compor a estrutura principal [^1]
      [^1]: Para verificar a estrutura completamente, visite o readme, na seção [Como reproduzir o projeto], a qual explica como acessar o notebook.

## 8. Resultados encontrados [^2]
[^2]: Para visualizar como as perguntas foram respondidas ou os resultados completos na íntegra, consulte o readme, na seção `Como rodar o projeto` e rode os notebooks do Google Colab

Durante a execução das tabelas, foram encontradas muitas respostas. Esta seção listará algumas delas

### 8.1 Sobre dados exploratórios:

Gasto total na câmara R$ 245.526.552,41
Média de gastos na câmara R$311.187,04

### 8.2 Líderes de gastos

Deputado [Pompeo de Mattos - ~R$ 654 mil]
Partido [PL - ~R$ 43 milhões]
Categoria [DIVULGAÇÃO DA ATIVIDADE PARLAMENTAR - R$ 96 milhões]
Fornecedor [TAM - ~R$ 25 milhões]
Estado [São Paulo - ~R$ 30 milhões]

### 8.3 Deputados advindos do filtro / pipeliene:
```
┌─────────────────┬────────────────────┬─────────┬─────────┬──────────────────────────┬───────────────────────┐
│    deputado     │    valor_total     │ partido │ estado  │ gasto_na_menor_categoria │ media_menor_categoria │
│     varchar     │       double       │ varchar │ varchar │          double          │        double         │
├─────────────────┼────────────────────┼─────────┼─────────┼──────────────────────────┼───────────────────────┤
│ Carlos Chiodini │ 415.655,55 │ MDB     │ SC      │                   610,31 │     308,22│
│ Mario Frias     │  395.795,80│ PL      │ SP      │                   366,36 │     308,22│
│ Marcelo Queiroz │ 465.119,80│ PSDB    │ RJ      │                   329,25 │     308,22│
│ Zezinho Barbary │ 489.547,19│ PP      │ AC      │                   1000,00 │     308,22 │
│ Antonio Andrade │ 501.331,88│ PSDB    │ TO      │                    490,00│     308,22│
│ Beto Richa      │ 457.529,91│ PSDB    │ PR      │                    380,00│     308,22│
└─────────────────┴────────────────────┴─────────┴─────────┴──────────────────────────┴───────────────────────┘

```
## 9. Limitações e Próximos Passos

### Limitações
* O uso de `txtFornecedor` / `txtCNPJCPF` está sujeito a pequenas variações de preenchimento na origem pública. Esses dados são tratados pelo pipeline, mas fica dependente da correta inserção por parte de quem alimenta a fonte de dados
* As consultas do notebook podem não estar o mais otimizado possível 
* A presença de possíveis outliers pode não ter sido devidamente tratada em alguns casos, como no pipeline final que responde a pergunta 07

### Próximas evoluções planejadas:
* Atribuir modelos preditivos, mediante conceitos de ciência de dados, para prever quais deputados gastarão muito mais do que toda a câmara.  
* Integração de agentes de IA para fornecer mais informações sobre os deputados em destaque
* Automação da ingestão via API de Dados Abertos da Câmara e possível ampliação da série histórica.

## 10. Referências
*Modelo: Nome, origem, [link] ou none (caso não se aplique)*

Curso de Estatística, teomewhy, [https://youtube.com/playlist?list=PLvlkVRRKOYFQGIZdz7BycJet9OncyXlbq&si=LOCB6j9DG-970Bu3]
Documentação Oficial da CEAP, Dados abertos, [https://dadosabertos.camara.leg.br/howtouse/2023-12-26-dados-ceap.html]
Documentação oficial do Pandas, Python, [https://pandas.pydata.org/docs/index.html]
Faculdade, IFBA, none
IA, Gemini, none


# Lakehouse no Databricks

## Objetivo
Construir um lakehouse no Databricks com a arquitetura medalhão

## Fluxo de desenvolvimento
````
            Dados brutos são ingeridos
                         ↓
                       Bronze
        Armazenamento dos dados originais
                         ↓
                       Silver
          Limpeza, padronização e tipagem
                         ↓
                        Gold
Dados transformados em tabelas estruturadas para análise
                         ↓
                Workflow no Databricks
                         ↓
                Dashboard no Databricks
````
## Como executar
1. Acessar o workspace do Databricks
2. Importar os notebooks disponibilizados na pasta ````notebooks/````
3. Configurar os caminhos dos arquivos CSV e as permissões necessárias
4. Executar os notebooks na ordem: Bronze, Silver e Gold.
5. Consultar as tabelas da camada Gold e acessar o dashboard publicado.

## Decisões de limpeza
- Remoção de registros duplicados utilizando o identificador id.
- Junção dos arquivos de detalhes e populares pelo identificador do filme, trazendo de populares apenas genre_ids.
- Conversão das colunas para os tipos de dados adequados.
- Padronização de textos, removendo espaços nas extremidades.
- Conversão dos códigos de idioma para letras minúsculas.
- Tratamento de valores iguais a zero em orçamento, receita e duração, considerando-os como dados não informados.
- Separação dos filmes sem título ou data de lançamento na tabela de filmes inválidos.
- Transformação dos gêneros em relacionamentos individuais entre filmes e gêneros.

## Camadas
#### Bronze — Dados originais
Responsável pela leitura dos arquivos CSV e armazenamento dos dados em tabelas Delta, preservando as colunas originais. Foram criadas as tabelas:
- bronze.tb_generos
- bronze.tb_filmes_popular
- bronze.tb_filmes_detalhes

#### Silver — Dados limpos e tratados
Responsável pela limpeza, padronização, conversão dos tipos de dados e organização dos relacionamentos. Tabelas criadas:
- silver.filme_genero	
- silver.filmes	
- silver.filmes_invalidos	
- silver.generos	

#### Gold — Dados para análise
Responsável pela construção das tabelas analíticas que respondem às quatro perguntas de negócio. Tabelas criadas:
- gold.gold_generos_filmes
- gold.gold_filmes_ano
- gold.gold_filmes_roi
- gold.gold_filmes_idioma

## Workflow
Foi desenvolvido um Job no Databricks com três tarefas:
1. Bronze - execução do notebook 01_bronze.
2. Silver - execução do notebook 02_silver, dependente da Bronze.
3. Gold - execução do notebook 03_gold, dependente da Silver.

## Dashboard
Foi desenvolvido um dashboard no Databricks utilizando exclusivamente as tabelas da camada Gold. O dashboard apresenta visualizações referentes às quatro perguntas de negócio:
1. Quais gêneros têm mais filmes, e qual é a nota média de cada um?
2. Como a quantidade de filmes varia por ano de lançamento?
3. Quais são os 10 filmes com maior ROI?
4. Quais idiomas originais são mais comuns, e qual é a nota média de cada um?

## Resposta de cada pergunta de negocio
#### P1 - Quais gêneros têm mais filmes, e qual é a nota média de cada um?
Os generos mais comuns são *ação* com 189 filmes e nota média de 7.12; *drama* com 175 filmes e nota média de 7.11. e *aventura* com um total de 146 filmes e nota média de 7.33. 

Percebe-se portanto que mesmo ação tendo uma maior quantidade de filmes publicados, aventura ainda possui maior nota entre as avaiações. Além disso, filmes o genero *Ocidente* possui apenas 2 publicações, mais uma nota méedia de 8.21, esse resultado demonstra a necessidade de cautela na interpretação da nota média, uma vez que a pequena quantidade de filmes publicados pode tornar a avaliação pouco representativa do gênero.

#### P2 - Como a quantidade de filmes varia por ano de lançamento?
Os anos com maior quantidade de filmes foram *2026*, *2025* e *2024*, com 126, 67 e 28 filmes, respectivamente. Já a menor quantidade registrada foi de apenas 1 filme por ano, sendo esse o cenário mais frequente nos anos de 1900. Isso demonstra uma concentração de lançamento nos recentes.

#### P3 - Quais são os 10 filmes com maior ROI?
| Filme                               | ROI    |
| ------------------------------------| ------ |
| Obsession                           | 119.23 |
| Star Wars                           | 69.49  |
| Game of Death                       | 57.82  |
| Your Name                           | 53.04  |
| Seven Samurai                       | 51.50  |
| Chainsaw Man - The Movie: Reze Arc  | 45.68  |
| The Godfather                       | 39.84  |
| Demon Slayer: Kimetsu no Yaiba Infinity Castle | 35.65  |
| Ne Zha                              | 32.76  |
| The Intouchables                    | 31.81  |

O filme Obsession apresenta o maior ROI, com aproximadamente 119,23, indicando que sua receita superior ao orçamento investido, considerando a fórmula utilizada. Esse resultado demonstra que o filme apresentou o maior retorno proporcional sobre o orçamento entre os títulos analisados.

*O ROI foi calculado utilizando a fórmula:*
````ROI = (Receita - Orçamento) / Orçamento````

#### P4 - Quais idiomas originais são mais comuns, e qual é a nota média de cada um?
Os idiomais mais comuns são: *inglês* com uma quantidade de filmes igual 361 e nota média de 7.01, *híndi* com 18 filmes e 5.20 de nota média e *espanhol* que tem 16 filmes com nota média de 6.62.

O inglês apresenta uma predominância significativa na quantidade de filmes registrados. Entretanto, entre os três idiomas analisados, os filmes em inglês apresentam uma avaliação média superior aos filmes em hindi, mas inferior à média dos filmes em espanhol.

## Limitações
- Compreensão da estrutura da plataforma, incluindo conceitos como Workspace, Catalog e gerenciamento de permissões

- Utilização das ferramentas do databricks

## Integrantes
1. Antônio Manoel dos Santos Silva
2. Bruna Freitas da Silva

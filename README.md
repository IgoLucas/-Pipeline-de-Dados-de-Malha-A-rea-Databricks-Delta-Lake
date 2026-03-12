# -Pipeline-de-Dados-de-Malha-A-rea-Databricks-Delta-Lake
Este repositório contém um projeto de Engenharia de Dados focado no processamento de grandes volumes de dados de voos comerciais. O objetivo foi transformar dados brutos em uma camada analítica para identificar gargalos de atrasos em estados específicos dos EUA.

 Arquitetura do Projeto

O projeto foi estruturado seguindo os princípios da Arquitetura de Medalhão (Medallion Architecture) dentro do ecossistema Databricks.
1. Camada de Processamento (Silver) - Notebook 1.1
   
2. Nesta etapa, realizamos a limpeza e a estruturação dos dados brutos:
•	Tratamento de Dados: Criação da métrica derivada Total_Delay (Soma de atrasos na partida e chegada).
•	Agregação: Consolidação dos dados por City e State para otimização de leitura.
•	Persistência: Armazenamento em formato Delta Lake no catálogo default para garantir a integridade dos dados (ACID).

3. Camada de Validação - Notebook 1.2
•	Verificação de consistência da tabela Delta.
•	Implementação de leitura via pandas-on-spark para validação de esquemas e tipos de dados.

4. Camada Analítica (Gold) - Notebook 1.3
Etapa focada em entregar valor de negócio através de Spark SQL:
•	Criação de Temporary Views para interoperabilidade entre Python e SQL.
•	Consultas analíticas para extração do Top 15 Cidades com maiores atrasos, filtrando por regiões estratégicas (Texas e California).
_______________________________________

🛠️ Tecnologias Utilizadas
•	Databricks Community (Ambiente de Cloud Computing)
•	Apache Spark (Motor de processamento distribuído)
•	Python (Pandas & PySpark) (Manipulação de dados)
•	Delta Lake (Camada de armazenamento e confiabilidade)
•	SQL (Consultas analíticas)

🚀 Desafios Técnicos Resolvidos
•	Inconsistência de Esquema: Identificação e correção de valores null através do ajuste da lógica de agrupamento na camada Silver.
•	Integração de Notebooks: Gerenciamento de persistência de dados para garantir que transformações em um notebook fossem visíveis em todo o pipeline.

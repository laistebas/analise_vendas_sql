# Análise de Performance de Vendas e Comportamento do Consumidor

Este projeto consiste na análise end-to-end de uma base de dados de vendas automotivas. O objetivo principal foi criar um dashboard de vendas com os principais indicadores de desempenho e com os principais drivers dos resultados do mês.

Principais perguntas respondidas:

Qual a eficiência do funil de conversão mês a mês?

Quais estados e marcas possuem maior representatividade no faturamento?

Qual o comportamento de tráfego dos usuários durante a semana para otimização de anúncios?


### Tecnologias utilizadas

Banco de Dados: PostgreSQL

Ferramenta de BI: Excel

Linguagem: SQL 

### Desenvolvimento Técnico (Queries SQL)

I. Performance Mensal e Eficiência de Conversão
Nesta etapa, consolidei a volumetria de leads (visitas) e vendas para calcular a saúde do negócio através da Taxa de Conversão e do Ticket Médio. Utilizei CTEs para organizar o processamento dos dados antes da junção final.

![query1](https://github.com/user-attachments/assets/07f45eff-0f04-48a7-a68b-d717291683d1)

<img width="554" height="260" alt="query1s" src="https://github.com/user-attachments/assets/e933bd9c-4fc6-4715-94b3-1796cb4b1d84" />

II. Liderança Regional (Market Share por Estado)
Análise geográfica para identificar as regiões com maior volume de vendas. Este insight ajuda na alocação de verba de marketing regional.

<img width="372" height="247" alt="query2" src="https://github.com/user-attachments/assets/8bb5aa7c-17fe-4de1-8aca-972a5f5978ee" />

<img width="236" height="130" alt="query2s" src="https://github.com/user-attachments/assets/849119a5-9b0e-4c3a-90d2-8e6aed1d8dbd" />

III. Ranking de Marcas e Market Share
Identificação das marcas mais vendidas no período atual para ajuste de estoque e parcerias com fornecedores.

<img width="367" height="221" alt="query3" src="https://github.com/user-attachments/assets/9444d7b4-73cd-4472-a100-1e0d4b028768" />

<img width="192" height="128" alt="query3s" src="https://github.com/user-attachments/assets/473db869-099e-40ec-839a-abe5277a6089" />

IV. Performance de Unidades (Lojas)
Ranking das concessionárias para identificar as unidades com melhor performance de vendas e replicar boas práticas.

<img width="364" height="236" alt="query4" src="https://github.com/user-attachments/assets/d91d2575-6d02-4471-a318-c102ceadfeae" />

<img width="277" height="136" alt="query4s" src="https://github.com/user-attachments/assets/d1d9daec-50e7-4206-a33c-be15ac974c42" />

V. Análise de Comportamento Temporal (Tráfego Web)
Análise de sazonalidade semanal utilizando funções de extração de data para identificar os dias de maior engajamento dos leads no site.

<img width="442" height="308" alt="query5" src="https://github.com/user-attachments/assets/69fd3d55-f9f6-48ce-b999-7f21554afb4f" />

<img width="255" height="165" alt="query5s" src="https://github.com/user-attachments/assets/06cb9177-a72c-4062-b180-7a8e8d8c29a7" />

### Visualização de Dados (Dashboard)

<img width="550" height="320" alt="dashboard_sql" src="https://github.com/user-attachments/assets/9bb02a86-c064-45d2-96f2-261b48def65c" />

Escalabilidade: Nos últimos 5 meses, a receita cresceu exponencialmente enquanto o ticket médio se manteve estável, provando ganho de escala em volume.

Eficiência Operacional: A taxa de conversão do funil saltou de 4% para 20%, validando a melhoria na qualidade dos leads e processos de venda.

Otimização de Marketing: O pico de acessos ocorre às segundas-feiras, indicando o momento ideal para concentração de investimentos em anúncios.

Core Business: O estado de São Paulo detém a dominância absoluta das vendas, sendo o pilar principal de receita da operação.

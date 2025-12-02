
Power BI Package for SQL Advanced Portfolio
==========================================

Files included:
- dw_fact_sales.csv
- dw_dim_customers.csv
- dw_dim_products.csv
- cohort_users.csv
- fraud_transactions.csv
- pq_*.m.txt  -> Power Query (M) scripts to load each CSV (copy into Power BI Advanced Editor)
- dax_measures.txt -> DAX measures to paste in Power BI
- README.md -> this file

Quick steps to create the Power BI report (fast):
1. Open Power BI Desktop.
2. Get Data -> Text/CSV -> select the CSV files in this folder.
   OR for cleaner loading: Get Data -> Blank Query -> Advanced Editor -> paste the pq_*.m.txt script for each dataset, then change File.Contents path if needed.
3. In Model view: create relationships:
   - dw_fact_sales[customer_id] -> dw_dim_customers[customer_id]
   - dw_fact_sales[product_id] -> dw_dim_products[product_id]
4. Create measures: open Modeling -> New measure and paste measures from dax_measures.txt.
5. Suggested visuals & pages:
   - Page 1: Overview KPI (Total Revenue measure, Card visuals), Revenue by Category (bar chart), Revenue by Segment (bar chart), Daily Revenue (line chart).
   - Page 2: Cohort Analysis (Matrix): Cohort (rows) x Months After Signup (columns) -> values: count of active users (use DAX to compute months difference or precompute in Power Query).
   - Page 3: Fraud Detection (Table of suspicious transactions filtered by amount > 3000), Map or filled map by location (if you add lat/long), Timeline of transactions (line/bar) and Cards (High Value Transaction Count, Average Transaction Amount).
6. Format visuals: use consistent colors, add slicers for date range and segment, enable interactions.
7. Export: File -> Export -> Power BI Template (.pbit) to share without data credentials, or publish to Power BI service if desired.

Tips to speed upload to GitHub:
- Keep CSVs small (they are already small).
- Add pbix only if you don't mind storing binary in repo; alternatively, upload the .pbit template or screenshots and the .pbix to Releases.
- Add README.md at repo root with project description and links to each PBIX/PBIT or screenshots.

pt br



Repositório com projetos completos para portfólio de Análise de Dados, usando:

SQL Avançado

Modelagem Dimensional (Star Schema)

Cohort Analysis

Detecção de Fraude

Painéis Power BI

DAX & Power Query (M)


Todos os datasets são sintéticos e podem ser usados livremente.


---

📁 Estrutura do Repositório

📦 powerbi-sql-portfolio
 ┣ 📂 data
 ┃ ┣ dw_fact_sales.csv
 ┃ ┣ dw_dim_customers.csv
 ┃ ┣ dw_dim_products.csv
 ┃ ┣ cohort_users.csv
 ┃ ┗ fraud_transactions.csv
 ┣ 📂 power-query
 ┃ ┣ pq_dw_fact_sales.m.txt
 ┃ ┣ pq_dw_dim_customers.m.txt
 ┃ ┣ pq_dw_dim_products.m.txt
 ┃ ┣ pq_cohort_users.m.txt
 ┃ ┗ pq_fraud_transactions.m.txt
 ┣ 📂 dax
 ┃ ┗ dax_measures.txt
 ┣ 📂 screenshots
 ┃ ┗ (adicione aqui as imagens dos dashboards)
 ┣ README.md
 ┗ powerbi_sql_portfolio.zip


---

🚀 Projetos Incluídos

1️⃣ Data Warehouse + Star Schema (Vendas)

Modelagem dimensional com fato e dimensões:

Fato: vendas

Dimensões: produtos e clientes

Métricas criadas:

Receita total

Receita por segmento

Receita por categoria

Receita diária



📌 Recursos usados:
SQL JOINS • SUMX • Power Query M • DAX Measures


---

2️⃣ Cohort Analysis (Retenção de Usuários)

Análise real usada por empresas como Netflix, Nubank, Spotify:

Definição de cohort por mês de entrada

Cálculo de months_after_signup

Tabela de retenção

Visualização com Matrix no Power BI


📌 Recursos usados:
Power Query • Cálculo de período • DAX


---

3️⃣ Fraud Detection (Detecção de Fraude)

Técnicas avançadas com SQL:

Identificação de transações anômalas (acima do 95º percentil)

“Impossible Travel”: usuário aparece em 2 cidades em menos de 10 min

Contagem de usuários com múltiplas ações suspeitas


📌 Recursos usados:
Anomalias • SQL Window Logic • Power BI


---

📊 Painéis criados no Power BI

Você pode inserir depois suas imagens aqui:

📸 Dashboard 1 — Overview de Vendas
📸 Dashboard 2 — Cohort Analysis
📸 Dashboard 3 — Fraud Detection


---

🛠️ Como usar este projeto

1. Importar dados

Abra o Power BI → Get Data → Text/CSV
Ou use Power Query:

Home → New Source → Blank Query → Advanced Editor
Cole o conteúdo dos arquivos .m.txt.


---

2. Criar Relacionamentos

dw_fact_sales[customer_id] → dw_dim_customers[customer_id]
dw_fact_sales[product_id] → dw_dim_products[product_id]


---

3. Criar Medidas DAX

Modeling → New Measure

Cole o conteúdo do arquivo dax/dax_measures.txt.


---

4. Criar Dashboards

✔ Página 1 — Sales Overview

Receita total (Card)

Receita por categoria (Bar)

Receita por segmento (Bar)

Receita diária (Line)

Filtros: segment, product, date


✔ Página 2 — Cohort Retention

Matrix: Cohort x Mês Após Cadastro

Heatmap automático com formatação condicional


✔ Página 3 — Fraud Detection

Tabela de transações suspeitas

Cartão: Count High-Value Transactions

Gráfico: transações por localização



---

🌐 Como publicar seu portfólio no GitHub Pages

1. Vá em Settings → Pages


2. Selecione branch: main


3. Pasta: /root


4. Clique em Save



Agora seu portfólio estará online.


---

🧑‍💻 Tecnologias Utilizadas

SQL (joins, group by, star schema, anomalias)

Power BI Desktop

DAX

Power Query M

Modelagem Dimensional

Análise Temporal

Visualização de Dados



---

📄 Licença

MIT — você pode usar, modificar e publicar livremente.



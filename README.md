# SQL Server: estudos e prática

Consultas, exemplos e desafios de T-SQL organizados por tema, com cenários de ERP de varejo. Também é onde acompanho a preparação para as certificações da Microsoft em dados e IA.

## Conteúdo

| Pasta | O que tem |
| :--- | :--- |
| [01-fundamentos](01-fundamentos) | `SELECT`, `WHERE`, `CASE`, `GROUP BY` e `HAVING` |
| [02-joins-subqueries](02-joins-subqueries) | `INNER JOIN`, `LEFT JOIN` e subquery correlacionada |
| [03-ctes-windows](03-ctes-windows) | CTE, `ROW_NUMBER` e acumulado com `SUM() OVER` |
| [04-stored-procedures](04-stored-procedures) | Procedure com parâmetros e table-valued function |
| [05-performance-indices](05-performance-indices) | Fragmentação, índices ausentes e índice de cobertura |
| [08-desafios-linx](08-desafios-linx) | Consulta de estoque por tamanho e desafio de vendas por PDV (em aberto) |
| [09-dp-800-sql-ai](09-dp-800-sql-ai) | Plano de estudos da DP-800: JSON, regex, embeddings, busca vetorial, RAG e MCP |
| [referencias](referencias) | Cheat sheet de T-SQL |

**Próximos módulos:** 06, administração e infraestrutura (backup, restore, segurança, SQL Agent), e 07, BI (views, star schema, Power BI).

## Antes de escrever a query

1. **O que preciso ver?** Qual é o resultado esperado.
2. **Quais tabelas têm essa informação?** De onde vêm os dados.
3. **O que essas tabelas têm em comum?** Quais são as chaves do `JOIN`.

## Certificações em preparação

**IA**
- [ ] AI-901: Azure AI Fundamentals
- [ ] DP-800: SQL AI Developer Associate ([plano de estudos](09-dp-800-sql-ai/README.md))

**Dados**
- [ ] DP-900: Azure Data Fundamentals
- [ ] DP-300: Azure Database Administrator Associate

## Ambiente

SQL Server 2019 e Azure SQL Database. Os recursos novos da DP-800, como o tipo `VECTOR` e as funções `REGEXP_*`, pedem SQL Server 2025 ou Azure SQL.

---

Alef Cantero · [canterolab.com.br](https://canterolab.com.br) · [Perfil no GitHub](https://github.com/Canterolab)

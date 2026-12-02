# 📦 SQL Server — Estudos e Prática

Repositório de estudos práticos em SQL Server, organizado por trilhas de aprendizado.
Desenvolvido durante a jornada de preparação para as certificações Microsoft de **dados** (DP-900, DP-300) e de **IA** (AI-901, DP-800).

## 🗺️ Trilhas

| Pasta | Conteúdo | Nível |
|-------|----------|-------|
| `01-fundamentos` | SELECT, WHERE, ORDER BY, tipos de dados | 🟢 Iniciante |
| `02-joins-subqueries` | INNER, LEFT, RIGHT, FULL JOIN, subqueries correlacionadas | 🟡 Intermediário |
| `03-ctes-windows` | WITH (CTE), ROW_NUMBER, RANK, PARTITION BY | 🟡 Intermediário |
| `04-stored-procedures` | Procedures, Functions, EXEC, parâmetros | 🟡 Intermediário |
| `05-performance-indices` | Índices, plano de execução, fragmentação, DMVs | 🔴 Avançado |
| `06-dba-infra` | Backup, restore, segurança, SQL Agent, monitoramento | 🔴 Avançado |
| `07-bi-power-bi` | Views para BI, star schema, conexão Power BI/Excel | 🔴 Avançado |
| `08-desafios-linx` | Exercícios baseados em tabelas reais do ERP Linx | 🔴 Real World |
| `09-dp-800-sql-ai` | Plano de estudos DP-800: JSON, REGEXP, embeddings, busca vetorial, RAG, MCP | 🤖 IA + SQL |
| `referencias` | Cheat sheets, templates e anotações de estudo | 📚 Referência |

## 🧠 Metodologia pré-query

Antes de escrever qualquer consulta, responda:
1. **O que preciso ver?** — qual é o resultado esperado?
2. **Quais tabelas têm essa informação?** — localizar as fontes de dados
3. **O que essas tabelas têm em comum?** — identificar as chaves de JOIN

## 🏅 Progresso de Certificação

**Trilha IA**
- [ ] AI-901 — Microsoft Azure AI Fundamentals
- [ ] DP-800 — SQL AI Developer Associate → [plano de estudos](09-dp-800-sql-ai/README.md)

**Trilha Dados**
- [ ] DP-900 — Azure Data Fundamentals
- [ ] DP-300 — Administering Microsoft Azure SQL Solutions

## 🛠️ Ambiente

- SQL Server 2019 (on-premises)
- Azure SQL Database
- ERP Linx Sistemas (varejo/PDV)

# 🤖 DP-800 — SQL AI Developer Associate

Plano de estudos para a certificação **Microsoft Certified: SQL AI Developer Associate** (exame **DP-800: Developing AI-Enabled Database Solutions**).

A prova junta o que eu já faço há 8+ anos (T-SQL, performance, segurança) com IA dentro do banco: embeddings, busca vetorial, RAG e MCP.

| | |
|---|---|
| 📄 Guia oficial | [Study guide DP-800](https://learn.microsoft.com/credentials/certifications/resources/study-guides/dp-800) |
| 🧪 Simulado oficial | [Practice Assessment (AI Skills Navigator)](http://aka.ms/DP800-PA) |
| 🎯 Nota mínima | 700 / 1000 |
| 🗓️ Duração do plano | 10 semanas · ~6 a 8 h por semana |

## 📊 Peso de cada domínio

| Domínio | Peso | Meu ponto de partida |
|---|---|---|
| Design and develop database solutions | 35–40% | 🟢 Forte em T-SQL clássico, aprender recursos novos (JSON, REGEXP, graph) |
| Secure, optimize, and deploy database solutions | 35–40% | 🟡 Forte em performance, aprender CI/CD e Data API builder |
| Implement AI capabilities in database solutions | 25–30% | 🔴 Novo: embeddings, vetores, RAG |

## 🛠️ Ambiente de laboratório

- **SQL Server 2025 Developer** (gratuito) — tem os recursos novos da prova (tipo `VECTOR`, `REGEXP_*`, JSON nativo). O SQL Server 2019 não tem.
- **Azure SQL Database** (camada gratuita) — para `sp_invoke_external_rest_endpoint`, Managed Identity e Data API builder.
- **VS Code** + extensão **MSSQL** + **SQL Database Projects**
- **GitHub** + **GitHub Copilot** (instruction files e MCP)
- Dados **fictícios** de varejo (produtos, vendas, chamados) — nunca dados reais de clientes.

---

## 🗓️ Plano semana a semana

### Semana 1 — Setup e diagnóstico
- [ ] Instalar SQL Server 2025 Developer e criar conta gratuita no Azure SQL
- [ ] Criar o banco de laboratório `VarejoLab` com dados fictícios (produtos, vendas, chamados)
- [ ] Fazer o **simulado oficial** sem estudar, só para medir o ponto de partida
- [ ] Anotar os tópicos com mais erros em `anotacoes.md`

### Semana 2 — Objetos de banco
- [ ] Tabelas especiais: **temporal**, **ledger**, **graph**, **in-memory**, **external**
- [ ] Colunas e índices **JSON**
- [ ] Constraints (PK, FK, UNIQUE, CHECK, DEFAULT) e **SEQUENCES**
- [ ] **Particionamento** de tabelas e índices; columnstore
- [ ] Views, funções escalares, table-valued functions, procedures e triggers (revisão rápida)

### Semana 3 — T-SQL avançado (recursos novos)
- [ ] Funções JSON: `JSON_OBJECT`, `JSON_ARRAY`, `JSON_ARRAYAGG`, `JSON_CONTAINS`, `OPENJSON`, `JSON_VALUE`
- [ ] Regex: `REGEXP_LIKE`, `REGEXP_REPLACE`, `REGEXP_SUBSTR`, `REGEXP_INSTR`, `REGEXP_COUNT`, `REGEXP_MATCHES`, `REGEXP_SPLIT_TO_TABLE`
- [ ] Fuzzy matching: `EDIT_DISTANCE`, `EDIT_DISTANCE_SIMILARITY`, `JARO_WINKLER_DISTANCE`
- [ ] Consultas de grafo com `MATCH`
- [ ] CTEs, window functions, subqueries correlacionadas e tratamento de erros (revisão)
- [ ] 💡 Lab: limpar cadastro de produtos com REGEXP e achar duplicados com fuzzy matching

### Semana 4 — Segurança e compliance
- [ ] **Always Encrypted** e criptografia por coluna
- [ ] **Dynamic Data Masking** e **Row-Level Security**
- [ ] Permissões por objeto e acesso **passwordless** (Microsoft Entra ID)
- [ ] Auditoria
- [ ] **Managed Identity** para endpoints de modelos; segurança de endpoints GraphQL, REST e MCP
- [ ] 💡 Lab: RLS para cada loja ver só as próprias vendas

### Semana 5 — Performance (meu forte: revisar e preencher lacunas)
- [ ] Níveis de isolamento e controle de concorrência
- [ ] Planos de execução, DMVs, **Query Store** e **Query Performance Insight**
- [ ] Blocking e deadlocks
- [ ] Recomendações de configuração do banco

### Semana 6 — CI/CD com SQL Database Projects
- [ ] Projetos **SDK-style**: criar, compilar e validar o modelo do banco
- [ ] Source control, branching, pull requests e conflitos
- [ ] Testes unitários e de integração; dados de referência no repositório
- [ ] Detectar **schema drift** e publicar mudanças
- [ ] Pipeline no **GitHub Actions** com aprovações, code owners e gestão de secrets
- [ ] 💡 Lab: colocar o `VarejoLab` como SQL Database Project neste repositório

### Semana 7 — Integrações com Azure
- [ ] **Data API builder**: arquivo de configuração, entidades REST e GraphQL, paginação, filtros, cache
- [ ] Expor tabelas, views e procedures; relacionamentos GraphQL; deploy do DAB
- [ ] Azure Monitor: Application Insights e Log Analytics
- [ ] Captura de mudanças: **CES**, **CDC**, **Change Tracking**, Azure Functions com SQL trigger, Logic Apps
- [ ] 💡 Lab: API REST de produtos com Data API builder

### Semana 8 — Modelos e embeddings
- [ ] Avaliar modelos externos (multimodal, multilíngue, tamanho, saída estruturada)
- [ ] Criar e gerenciar **external models**
- [ ] Escolher colunas e definir **chunks** para embeddings
- [ ] Gerar embeddings e escolher como mantê-los atualizados (trigger, Change Tracking, CDC, CES, Functions, Foundry)
- [ ] 💡 Lab: gerar embeddings da descrição dos produtos

### Semana 9 — Busca inteligente
- [ ] Full-text vs. busca vetorial semântica vs. busca **híbrida**
- [ ] Tipo `VECTOR`, índices vetoriais e tamanho
- [ ] `VECTOR_NORMALIZE`, `VECTOR_DISTANCE`, `VECTORPROPERTY`, `VECTOR_SEARCH`
- [ ] **ANN vs. ENN**; tipos de índice e métricas de distância
- [ ] Busca híbrida com **Reciprocal Rank Fusion (RRF)** e avaliação de performance
- [ ] 💡 Lab: "tênis confortável pra corrida" encontrando produtos sem a palavra exata

### Semana 10 — RAG, ferramentas de IA e reta final
- [ ] Casos de uso de **RAG**
- [ ] Montar prompt e chamar o modelo com `sp_invoke_external_rest_endpoint`
- [ ] Converter resultados para JSON, enviar ao modelo e extrair a resposta
- [ ] **GitHub Copilot**: instruction files, escolha de modelo, impacto de segurança
- [ ] Conectar a servidores **MCP** (SQL Server e Fabric lakehouse)
- [ ] 💡 Lab final: RAG em T-SQL respondendo perguntas sobre os chamados de suporte
- [ ] Refazer o simulado oficial — meta: **acima de 80%** antes de agendar
- [ ] Agendar a prova 🎯

---

## 🧪 Projeto prático contínuo: `VarejoLab`

Um único banco de laboratório que evolui a cada semana e vira portfólio:

```
VarejoLab
├── Produtos      → JSON, REGEXP, fuzzy, embeddings, busca vetorial/híbrida
├── Vendas        → particionamento, RLS por loja, Query Store
├── Chamados      → full-text, embeddings, RAG
└── Projeto SQL   → CI/CD com GitHub Actions + Data API builder
```

## 📝 Registro de progresso

| Semana | Data | Horas | Simulado | Observações |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

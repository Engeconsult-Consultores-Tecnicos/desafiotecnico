# Desafio Técnico — Desenvolvedor Full Stack Júnior

## Objetivo

Construir uma aplicação web completa que simule um fluxo real de produção: tratamento e carga idempotente de dados a partir de uma planilha Excel, modelagem relacional em PostgreSQL, camada analítica em SQL (`VIEW`s de insights prontas para BI), API REST com controle de acesso, frontend moderno em TypeScript e ambiente reproduzível com Docker.

Mais do que apenas "fazer funcionar", este desafio avalia sua capacidade de:

- Tomar e justificar decisões técnicas com autonomia
- Dar sentido a dados reais e propor insights úteis para tomada de decisão
- Escrever código limpo, organizado e sustentável para manutenção em equipe
- Aplicar boas práticas de segurança, controle de acesso e proteção de dados (LGPD)
- Comunicar ideias e trade-offs com clareza

---

## Contexto

Você recebeu uma planilha Excel contendo registros de demandas/projetos internos que hoje são controlados manualmente e apresentam inconsistências de preenchimento.

Seu objetivo é construir uma solução que permita:

- Tratar e importar os dados de forma confiável e idempotente para o PostgreSQL
- Criar `VIEW`s SQL analíticas que transformem esses dados em insights claros para gestão (prontas para consumo por Power BI ou outra ferramenta de BI)
- Gerenciar os registros via aplicação web com autenticação e controle de acesso
- Subir todo o ambiente localmente via Docker Compose

> **Arquivo de entrada:** utilize a planilha Excel fornecida junto ao desafio (ou, se optar pelo **Bônus de Automação**, extraia o arquivo diretamente da plataforma descrita na seção de Bônus).

---

## Stack Esperada

- **Backend:** Go (ex.: Gin, Fiber, `net/http`) ou Python (FastAPI ou Django)
- **Frontend:** Vue 3 ou React com **TypeScript**
- **Banco de Dados:** PostgreSQL
- **Infraestrutura:** Docker e Docker Compose

---

## Etapas do Desafio

### 1. Ingestão, Tratamento e Modelagem (PostgreSQL)

Crie um processo de carga — um **script CLI simples** já atende 100% (ou, se preferir, um endpoint de upload na API) — que leia a planilha Excel, saneie os dados e os armazene no PostgreSQL.

#### O que fazer:

- **Tratamento:** limpar nulos, padronizar formatos/domínios, corrigir inconsistências e lidar com eventuais duplicidades.
- **Idempotência:** executar a importação novamente com o mesmo arquivo **não** deve duplicar registros no banco.
- **Modelagem relacional:** criar tabelas normalizadas (PK/FK, tipos adequados) e campos básicos de auditoria (ex.: `created_at`, `updated_at`, `created_by`).
- **Migrations versionadas:** criar a estrutura do banco via ferramenta de migration (ex.: Alembic, Django Migrations, Goose, Migrate), e não apenas por SQL rodado manualmente.

---

### 2. Camada Analítica — `VIEW`s SQL de Insights (Prontas para BI)

Em vez de exigir a construção de um dashboard em ferramenta externa, queremos avaliar sua **criatividade analítica e domínio de SQL** preparando a camada de dados que alimentaria um Power BI.

#### O que fazer:

- Crie de **3 a 4 `VIEW`s SQL** no PostgreSQL (via migration ou script SQL versionado) que respondam perguntas reais de negócio sobre a planilha, sem expor dados internos sensíveis (como credenciais/tabelas de usuários).
- **Você tem liberdade criativa para propor os insights.** Alguns exemplos de direção (não obrigatórios):
  - Projetos mais demandantes ou ranking de priorização
  - Sobrecarga / distribuição de demandas por área ou responsável
  - Riscos de prazo (ex.: atrasos, prazos curtos, projetos sem data final)
  - Anomalias ou inconsistências de negócio nos dados

---

### 3. Backend (API REST + Segurança e Controle de Acesso)

Construa uma API REST organizada e preparada para manutenção.

#### O que fazer:

- **Autenticação e Autorização (RBAC):**
  - Login com credenciais (ex.: JWT) e armazenamento seguro de senhas (hash).
  - Pelo menos **2 perfis de acesso** validados no backend:
    - `admin`: pode visualizar, criar, editar e deletar registros.
    - `viewer`: pode apenas visualizar/consultar os dados.
  - Disponibilize usuários de teste (via seed ou instruções no README) para facilitar a avaliação.
- **CRUD completo:**
  - Listagem com **paginação e filtros**.
  - Criação, edição e exclusão com validação de entrada, status HTTP adequados e tratamento padronizado de erros.
- **Boas práticas de produção:**
  - Configurações via variáveis de ambiente (inclua `.env.example` e **nunca** commite segredos).
  - Logs claros na API (sem vazar senhas, tokens ou dados pessoais sensíveis).
  - Endpoint de saúde (`GET /health`).
  - **Testes automatizados:** cubra ao menos os fluxos críticos (ex.: autenticação/permissões e regra de importação ou CRUD).

---

### 4. Frontend (Vue ou React + TypeScript)

Crie uma interface enxuta, funcional e tipada com TypeScript consumindo a API.

#### O que fazer:

- Tela de login e proteção de rotas autenticadas.
- Listagem de registros com filtros e paginação.
- Formulários para criar, editar e excluir registros (com feedback de loading, erros e confirmação).
- Respeitar os perfis na interface (ex.: ocultar ou desabilitar ações de escrita para o perfil `viewer`, mantendo a garantia real no backend).

---

### 5. Infraestrutura (Docker Compose)

Configure um `docker-compose.yml` na raiz do projeto (monorepo) que suba toda a solução localmente com poucos comandos:

- PostgreSQL (com porta `5432` exposta)
- Backend (executando migrations e seed inicial, ou com comando documentado)
- Frontend

---

## Documentação de Raciocínio (Obrigatório no README)

Queremos entender **como você pensa**, não apenas o código final. No `README.md` da sua entrega, inclua o passo a passo de como rodar o projeto (com credenciais de teste) e responda de forma direta (1 parágrafo por item):

1. **Saneamento, Modelagem e Idempotência:** quais inconsistências você encontrou na planilha, qual regra de tratamento adotou, por que modelou as tabelas dessa forma e como garantiu que reimportações não dupliquem dados?
2. **Insights (`VIEW`s SQL):** quais perguntas de negócio cada uma das suas `VIEW`s responde e por que você escolheu esses indicadores?
3. **Segurança e Visão de Produção:** como você protegeu as rotas e os dados da aplicação (LGPD), e o que mudaria na arquitetura para escalar para 1 milhão de linhas ou atender várias empresas isoladas (*multi-tenant*)?
4. **Uso de IA no Desenvolvimento:** o uso de IA (ChatGPT, Claude, Copilot, etc.) é **permitido e incentivado**. Conte quais ferramentas utilizou e dê **1 ou 2 exemplos concretos** de algo que a IA sugeriu de forma incorreta, insegura ou mal estruturada — e como você identificou e corrigiu.

---

## Bônus (Opcionais)

Itens abaixo **não são obrigatórios**, mas são ótimos diferenciais caso você tenha tempo:

- **Dashboard conectado às suas `VIEW`s:** página enxuta em Power BI (`.pbix` + prints), Metabase (no Docker Compose) ou aba de Insights no próprio frontend.
- **Automação de extração da plataforma online:** script (ex.: Playwright, Selenium ou Requests) com retries e tratamento de erros para baixar a planilha automaticamente:
  - **URL:** https://desafioti.engeconsult.com.br/
  - **Usuário:** `candidato`
  - **Senha:** `123456`
- **Processamento assíncrono** na importação (ex.: Redis + Celery ou goroutines/worker).
- **Pipeline simples de CI** (ex.: GitHub Actions rodando lint e testes).
- **IA aplicada sobre os dados** (ex.: resumo executivo ou consulta em linguagem natural via LLM).

---

## Entrega

Seu repositório (monorepo) deve conter:

- Código-fonte completo (Backend, Frontend e módulo/script de ingestão)
- Migrations do banco e SQL das `VIEW`s de insights
- `docker-compose.yml` e `.env.example`
- Testes automatizados
- `README.md` com instruções de execução e respostas da seção **Documentação de Raciocínio**

---

## Critérios de Avaliação

- **Raciocínio e criatividade analítica:** clareza nas decisões documentadas e qualidade dos insights propostos nas `VIEW`s SQL
- **Organização e manutenibilidade:** legibilidade, separação de responsabilidades e facilidade para rodar o projeto
- **Modelagem e dados:** integridade relacional, saneamento e idempotência na carga
- **Segurança e boas práticas:** controle de acesso real no backend, proteção de dados sensíveis, testes e tratamento de erros
- **Qualidade do Frontend:** tipagem TypeScript e usabilidade do CRUD

> **Sobre a etapa seguinte:** após a entrega, realizaremos uma breve conversa técnica baseada no seu repositório para discutir as decisões tomadas, explorar trade-offs e conversar sobre possíveis evoluções do código.

---

## Observação Final

Foque em estabilidade, clareza e boas práticas reais de produção.

Preferimos:

- Uma solução **enxuta, bem estruturada, segura e bem explicada**

do que:

- Uma solução **complexa, frágil ou cheia de código que você não domina**

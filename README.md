# Desafio Técnico — Desenvolvedor Júnior (Backend + Dados)

## Objetivo

Construir uma solução simples que automatize a coleta, tratamento, armazenamento e visualização de dados, simulando um fluxo real de engenharia de dados + aplicação web.

O desafio avalia sua capacidade de:

- Resolver problemas reais
- Trabalhar com dados
- Estruturar backend e banco
- Criar uma interface simples
- Explicar suas decisões

## Contexto

Você terá acesso a uma plataforma online que exige login e permite exportação de dados em Excel.

### Acesso à Plataforma

**URL:** https://desafioti.engeconsult.com.br/

**Credenciais de Teste:**
- **Usuário:** candidato
- **Senha:** 123456

Seu objetivo é automatizar esse fluxo e construir uma aplicação que permita:

- Extrair os dados automaticamente
- Processar e organizar os dados
- Armazenar em um banco relacional
- Visualizar e editar os dados
- Gerar insights simples

## Etapas do Desafio

### 1. Automação de Extração de Dados

Crie um script que:

- Acesse a plataforma online
- Realize login automaticamente
- Navegue até a área de exportação
- Baixe o arquivo Excel

#### Ferramentas sugeridas:

- Playwright / Selenium
- Requests (se houver API)
- Outras abordagens (justifique)

#### Avaliação:

- Funcionamento da automação
- Robustez (ex: falhas, retries)
- Clareza do código
- Escolha de tecnologia

### 2. Tratamento dos Dados

Leia o arquivo Excel e processe os dados:

- Limpeza (nulos, formatos)
- Padronização
- Organização das colunas

#### Ferramentas sugeridas:

- Pandas
- OpenPyXL

#### Avaliação:

- Qualidade do tratamento
- Clareza das transformações
- Organização do código
- Uso correto das ferramentas

### 3. Modelagem e Armazenamento (PostgreSQL)

Crie um banco de dados relacional para armazenar os dados.

#### Conexão ao Banco de Dados

**Host:** consulte o email enviado
**Database:** treinamento  
**Usuário:** consulte o email enviado  
**Senha:** consulte o email enviado  
**SSL Mode:** require  
**Channel Binding:** require

**Variáveis de Ambiente:**
```bash
PGHOST='[Host fornecido]'
PGDATABASE='treinamento'
PGUSER='[usuario fornecido]'
PGPASSWORD='[senha fornecida]'
PGSSLMODE='require'
PGCHANNELBINDING='require'
```

#### O que fazer

Você deve:

- Definir tabelas
- Criar relacionamentos
- Normalizar quando necessário
- Inserir os dados tratados

#### Avaliação:

- Qualidade do modelo relacional
- Uso de chaves (PK/FK)
- Organização das tabelas
- Pensamento em escalabilidade

### 4. Visualização de dados (Power BI  Looker Studio, Tableau caso não tenha experiencia utilize streamlit ou Matplotlib)

Conecte a plataforma ao banco PostgreSQL e crie um dashboard com:

- Métricas relevantes
- Gráficos claros
- Boa organização visual

#### Avaliação:

- Escolha das métricas
- Clareza visual
- Organização do dashboard
- Capacidade de gerar insight

### 5. Aplicação Web (CRUD)

Crie uma aplicação web (monorepo) com:

- Backend (API)
- Frontend

A aplicação deve permitir:

- Visualizar dados
- Editar registros
- Criar novos dados
- Deletar dados

#### Stack recomendado:

- Backend: Go, Node, Python
- Frontend: Vue, React, HTML simples

#### Avaliação:

- Estrutura do backend (rotas, organização)
- Qualidade da API
- Funcionalidade do CRUD
- Clareza da interface (foque em tornar funcional)

## Bônus

- Aplicação dockerizada (docker-compose)
- Modelagem de dados mais robusta (pensando em crescimento)
- Uso de IA no desenvolvimento (explicar como usou)
- Insights adicionais sobre os dados

## Uso de IA

Permitido e incentivado.

No README, explique:

- O que você utilizou (ChatGPT, Copilot, etc.)
- O que foi gerado automaticamente
- O que você adaptou/manual fez

Queremos entender seu raciocínio, não só o resultado.

## Entrega

Seu repositório deve conter:

- Código fonte completo
- Script de automação
- Estrutura do banco
- Arquivos de tratamento
- Aplicação web
- Dashboard (ou instruções)
- README.md com:
  - Como rodar o projeto
  - Decisões técnicas
  - O que priorizou e por quê

## Critérios Gerais de Avaliação

- Clareza e organização do código
- Capacidade de resolver problemas
- Estrutura de dados
- Qualidade da modelagem
- Simplicidade e funcionalidade
- Explicação no README

## Observação Final

Foque em estabilidade, funcionamento limpo e um código objetivo.

Preferimos:

- Uma solução simples e funcional

do que

- Uma solução incompleta e complexa

#  WhatsApp Automação

Sistema de automação para atendimento via WhatsApp utilizando **N8N**, **WAHA**, **PostgreSQL** e **Inteligência Artificial**, hospedado em uma **VPS da Hostinger**.

O projeto tem como objetivo automatizar o atendimento de usuários, mantendo histórico das conversas, executando ferramentas quando necessário e utilizando um agente de IA para gerar respostas inteligentes.

---

## Visão Geral

A aplicação utiliza o **N8N** como orquestrador dos fluxos de automação, recebendo mensagens enviadas pelo WhatsApp através do **WAHA**, processando-as por um agente de Inteligência Artificial e armazenando todas as interações em um banco de dados PostgreSQL.

---

##  Tecnologias Utilizadas

- Hostinger VPS
- Docker
- N8N
- WAHA (WhatsApp HTTP API)
- PostgreSQL
- GitHub
- OpenAI
- Webhooks
- HTTP Requests

---

# Arquitetura

```mermaid
flowchart LR

WhatsApp

WAHA

N8N

AI["AI Agent"]

PostgreSQL

Hostinger

WhatsApp --> WAHA

WAHA --> N8N

N8N --> AI

AI --> N8N

N8N --> PostgreSQL

Hostinger --> WAHA

Hostinger --> N8N

Hostinger --> PostgreSQL
```

---

# Fluxo de Teste

O primeiro fluxo foi desenvolvido para validar toda a comunicação entre os serviços.

### Funcionalidades

- Recebimento de mensagens via Webhook
- Verificação de mensagens de grupos
- Normalização dos dados
- Consulta ao histórico
- Processamento pela IA
- Envio da resposta
- Armazenamento da conversa

```mermaid
flowchart TD

A[Webhook]
--> B{É grupo?}

B -->|Sim| Z[Encerrar]

B -->|Não| C[Edit Fields / Set]

C --> D[PostgreSQL<br/>Buscar Histórico]

D --> E[AI Agent]

E --> F[HTTP Request<br/>Enviar WhatsApp]

F --> G[PostgreSQL<br/>Salvar Conversa]
```

---

# Fluxo Principal

Após a validação do fluxo inicial foi construída uma versão mais robusta, adicionando segurança, controle e persistência dos dados.

### Funcionalidades

- Validação do payload
- Identificação de grupos
- Normalização dos dados
- Verificação de blacklist
- Rate Limit / Anti-Spam
- Busca do cliente
- Consulta ao histórico
- Processamento por IA
- Execução de ferramentas
- Envio da resposta
- Registro da conversa
- Registro de logs

```mermaid
flowchart TD

A[Webhook]
--> B[Validar Payload]

B --> C{É grupo?}

C -->|Sim| Z[Encerrar]

C -->|Não| D[Normalizar Dados]

D --> E[Verificar Blacklist]

E --> F[Rate Limit / Anti-Spam]

F --> G[Buscar Cliente<br/>PostgreSQL]

G --> H[Buscar Histórico]

H --> I[AI Agent]

I --> J{Precisa de ferramenta?}

J -->|Sim| K[Executar Tool]

K --> L[AI Agent]

J -->|Não| M[Enviar Resposta]

L --> M

M --> N[Salvar Conversa]

N --> O[Salvar Logs]
```

---

# Estrutura do Projeto

```
.
├── docker/
│   ├── docker-compose.yml
│   └── .env
│
├── workflows/
│   ├── fluxo-teste.json
│   └── fluxo-principal.json
│
├── docs/
│   └── documentação.md
│
└── README.md
```

> A estrutura acima representa a organização prevista do projeto e pode ser ajustada conforme a evolução do desenvolvimento.

---

# Funcionalidades

- Recebimento de mensagens do WhatsApp
- Atendimento automatizado utilizando IA
- Histórico de conversas
- Banco de dados PostgreSQL
- Sistema de Logs
- Blacklist
- Anti-Spam
- Rate Limit
- Execução de ferramentas (Tools)
- Arquitetura modular
- Fluxos desenvolvidos em N8N

---

# Status do Projeto

###  Concluído

- VPS criada na Hostinger
- Docker configurado
- N8N instalado
- WAHA instalado
- Integração Hostinger ↔ N8N
- Integração WAHA ↔ N8N
- Repositório GitHub criado
- Fluxo de testes desenvolvido
- Fluxo principal estruturado
- PostgreSQL integrado

###  Em desenvolvimento

- Implementação das Tools
- Memória da IA
- Melhorias no sistema de Logs
- Tratamento avançado de erros
- Monitoramento
- Deploy para produção

---

# Objetivo

Construir uma plataforma escalável de automação para atendimento via WhatsApp, utilizando Inteligência Artificial para oferecer respostas contextuais, integração com banco de dados e possibilidade de expansão através de ferramentas externas.

---

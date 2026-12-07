# 🏥 MultiClinic — Backend API

API REST multi-tenant para gestão de clínicas odontológicas e de estética.
Responsável por autenticação, agendamentos, prontuário eletrônico, financeiro,
controle de estoque e conformidade com LGPD e normas sanitárias aplicáveis.

![Node](https://img.shields.io/badge/Node.js-20.x-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-Proprietary-red)

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Stack Técnica](#-stack-técnica)
- [Arquitetura Multi-tenant](#-arquitetura-multi-tenant)
- [Modelo de Dados](#-modelo-de-dados)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Scripts Disponíveis](#-scripts-disponíveis)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints da API](#-endpoints-da-api)
- [Modelo de Permissões (RBAC)](#-modelo-de-permissões-rbac)
- [Integrações](#-integrações)
- [Conformidade & Segurança](#-conformidade--segurança)
- [Migrations](#-migrations)
- [Deploy](#-deploy)
- [Troubleshooting](#-troubleshooting)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

O **MultiClinic Backend** é uma API Node.js/Express que atende múltiplas clínicas
(tenants) na mesma instância, com **isolamento total de dados por clínica**.

Cada clínica possui um período de teste inicial e, após esse prazo, precisa
possuir uma assinatura ativa para continuar utilizando o sistema. A cobrança
é feita via gateway de pagamentos com suporte a cartão, PIX e boleto.

O sistema cobre **duas verticais**:

- 🦷 **Odontologia** — odontograma, prontuário e evoluções clínicas
- 💉 **Estética** — fotos antes/depois, aplicação de produtos com rastreio
  de lote, consentimento de imagem (LGPD) e receita diferida de pacotes

---

## ✨ Funcionalidades

### 🔐 Autenticação & Sessão
- Login de **clínica** (gestor/proprietário) e de **colaborador**
- Sessão única por usuário (bloqueia login simultâneo em dispositivos diferentes)
- Recuperação de senha por e-mail com token de uso único e expiração curta
- Rate limit em endpoints sensíveis de autenticação

### 🏢 Multi-tenancy & Assinatura
- Isolamento por clínica em **todas** as queries
- Período de teste automático no cadastro público
- **Bloqueio automático** após expiração do teste sem assinatura ativa
- Planos com limites distintos de profissionais
- Checkout no gateway de pagamentos + webhook de confirmação
- Endpoint leve de consulta de status de assinatura para polling do frontend

### 📅 Agenda Clínica
- CRUD de agendamentos com **detecção de conflito de horário**
- Ciclo de status controlado (agendado → confirmado → em atendimento → finalizado / cancelado)
- **Regras de transição de status por cargo**
- Reagendamento, progresso de procedimento e marcação de pagamento
- Filtros por data, período, profissional e status

### 🩺 Prontuário Eletrônico
- **Evoluções clínicas** com procedimentos realizados e anexos
- **Odontograma** versionado
- **Fotos do paciente** (antes / depois / evolução / documentação)
- **Pacotes de sessões** com débito controlado

### 💉 Estética (Compliance)
- Catálogo de produtos com registro sanitário
- **Lotes com rastreabilidade** (validade, fornecedor, nota fiscal)
- **Aplicações** vinculadas a lote e paciente (rastreamento reverso)
- **Consentimento de imagem LGPD** (clínico vs marketing, com revogação)
- **Receita diferida** — reconhecimento automático por trigger ao debitar sessão

### 📦 Estoque
- Movimentações (entrada / saída / ajuste)
- Consumo vinculado a paciente e agendamento
- Alertas de estoque baixo / esgotado

### 🛡 Governança
- **Auditoria automática** em todas as escritas sensíveis
- **RBAC** granular com permissões por cargo
- Hash de senha com bcrypt
- Helmet + CORS restrito + rate limit global

---

## 🛠 Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Node.js 20 |
| Framework | Express 4 |
| Banco | PostgreSQL 16 (`pg`) |
| Auth | JWT + bcrypt |
| E-mail | Nodemailer (SMTP) |
| Pagamentos | Gateway de pagamentos (integração própria) |
| Segurança | Helmet, CORS, express-rate-limit |

---

## 🏗 Arquitetura Multi-tenant

**Estratégia:** *Shared Database, Shared Schema* com coluna de tenant em todas
as tabelas de domínio.

```mermaid
graph LR
  U[Usuário] -->|JWT com tenant| API[Express]
  API -->|WHERE tenant = $1| DB[(PostgreSQL)]
  API -->|cria assinatura| GW[Gateway de Pagamentos]
  GW -->|webhook| API
  API -->|SMTP| MAIL[Nodemailer]
```

**Regras de isolamento:**

1. Todo `req.user` é decodificado do JWT e contém o identificador da clínica.
2. Todas as queries filtram obrigatoriamente pelo tenant.
3. Middleware de autenticação **rejeita JWT sem tenant vinculado**.
4. Chaves estrangeiras garantem integridade dentro do tenant.

---

## 🗄 Modelo de Dados

Tabelas principais (criadas no schema base):

| Grupo | Descrição |
|-------|-----------|
| Clínicas | Tenant raiz — dados cadastrais, plano, período de teste e status de assinatura |
| Usuários | Colaboradores da clínica com cargos definidos |
| Pacientes | Pacientes vinculados a cada clínica |
| Procedimentos | Catálogo de procedimentos por clínica |
| Agendamentos | Núcleo do sistema — status, valor, progresso, validação de conflito |
| Pagamentos | Faturamento e caixa |
| Auditoria | Log de ações sensíveis |
| Tokens de reset | Recuperação de senha com hash |
| Sessões ativas | Controle de sessão única por usuário |

Tabelas complementares (migrations):

| Migration | Conteúdo |
|-----------|----------|
| `001` | Odontograma, fotos, termos de consentimento, pacotes, sessões, evoluções, unidades e comissões |
| `002` | Produtos estéticos, lotes, aplicações, consentimento de imagem, receita diferida + trigger |
| `003` | Movimentações de estoque + vínculo de consumo a paciente/agendamento |

> Nomes exatos de tabelas e colunas não são listados aqui por segurança.
> Consulte os arquivos de migration no repositório.

---

## ⚙️ Pré-requisitos

- Node.js **≥ 20**
- PostgreSQL **≥ 16**
- Conta em gateway de pagamentos (sandbox ou produção)
- Servidor SMTP configurado
- (Opcional) Túnel público para testes de webhook em ambiente local

---

## 🚀 Instalação

```bash
# 1. Clone
git clone <url-do-repositorio>
cd multiclinic-backend

# 2. Instale dependências
npm install

# 3. Configure o .env a partir do .env.example
cp .env.example .env

# 4. Crie o banco e aplique o schema + migrations
npm run db:create
# aplique o schema base e as migrations em ordem (ver seção Migrations)

# 5. (Opcional) Popule dados iniciais de desenvolvimento
npm run db:seed

# 6. Suba o servidor
npm run dev
```

A API ficará disponível na porta configurada (padrão `3001`), com health check
em `GET /health`.

---

## 🔑 Variáveis de Ambiente

Crie um `.env` na raiz seguindo o `.env.example` do projeto. Grupos de
variáveis necessárias:

| Grupo | Finalidade |
|-------|-----------|
| Servidor | Ambiente, porta, origens permitidas, URL do frontend |
| Banco | String de conexão e limite de pool |
| JWT | Segredo e tempo de expiração |
| SMTP | Credenciais de envio de e-mail |
| Gateway | Chave de API e token de webhook |

> **Nunca comite o `.env`.** Todos os valores reais devem permanecer fora do
> repositório. O `.env.example` serve apenas como referência de estrutura.

---

## 📜 Scripts Disponíveis

```bash
npm run dev           # Servidor com reload (desenvolvimento)
npm start             # Produção
npm run db:create     # Cria o banco
npm run db:seed       # Popula dados iniciais (ambiente de dev)
npm run db:check      # Verifica integridade dos dados
npm run webhook:setup # Configura webhook no gateway de pagamentos
npm run token -- <email>  # Gera JWT para testes
```

---

## 📁 Estrutura de Pastas

```
src/
├── app.js                    # Bootstrap Express + middlewares globais
├── server.js                 # Entry point
├── config/
│   ├── database.js           # Pool PostgreSQL
│   └── mailer.js             # Nodemailer + templates de e-mail
├── middleware/
│   ├── auth.js               # Valida JWT e injeta req.user
│   ├── rbac.js               # checkPermission() por cargo
│   └── audit.js              # Grava log de auditoria após sucesso
├── modules/                  # Um diretório por domínio
│   ├── auth/
│   ├── clinicas/
│   ├── usuarios/
│   ├── pacientes/
│   ├── procedimentos/
│   ├── agendamentos/
│   ├── pagamentos/
│   ├── materiais/
│   ├── odontogramas/
│   ├── fotos/
│   ├── evolucoes/
│   ├── pacotes/
│   ├── produtos_estetica/
│   ├── lotes_produto/
│   ├── aplicacoes/
│   ├── consentimentos_imagem/
│   ├── receita_diferida/
│   └── assinaturas/
├── routes/                   # Agrupador de rotas
├── utils/                    # Validadores (CPF/CNPJ/e-mail)
├── schema.sql                # Schema base
└── migrations/               # Migrations complementares
```

Cada módulo segue o padrão `<nome>.controller.js` + `<nome>.routes.js`.

---

## 📡 Endpoints da API

Prefixo base: `/`. Todas as rotas (exceto públicas) exigem
`Authorization: Bearer <token>`.

### 🔓 Públicas

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/auth/login` | Login de colaborador |
| POST | `/auth/clinica/login` | Login de gestor |
| POST | `/auth/forgot-password` | Solicita recuperação de senha |
| POST | `/auth/reset-password` | Aplica nova senha |
| POST | `/auth/logout` | Encerra sessão |
| POST | `/clinicas/register` | Cadastro público de clínica |
| POST | `/assinaturas/webhook` | Webhook do gateway de pagamentos |
| GET  | `/health` | Health check |

### 🔒 Autenticadas — grupos principais

| Grupo | Rotas |
|-------|-------|
| Sessão | `/auth/me` |
| Usuários | CRUD em `/usuarios` |
| Pacientes | CRUD em `/pacientes` |
| Agendamentos | CRUD + status + reagendamento + progresso + pagamento |
| Prontuário | `/evolucoes`, `/odontogramas`, `/fotos` |
| Pacotes | `/pacotes` + débito de sessão |
| Estética | `/produtos-estetica`, `/lotes-produto`, `/aplicacoes` |
| LGPD | `/consentimentos-imagem` |
| Financeiro | `/pagamentos`, `/receita-diferida` |
| Estoque | `/materiais` + movimentações |
| Assinatura | `/assinaturas/checkout`, `/assinaturas/status` |

> Lista detalhada com métodos, permissões e payloads: consulte cada
> `*.routes.js` no diretório `modules/`.

---

## 🔐 Modelo de Permissões (RBAC)

Permissões são atribuídas por **cargo** e validadas no middleware `rbac.js`.

| Cargo | Escopo |
|-------|--------|
| `proprietario` / `gestor` | Acesso total |
| `atendente` | Pacientes, agendamentos (criar/reagendar/cancelar), leitura geral |
| `financeiro` | Caixa, pagamentos, dashboard, leitura geral |
| `dentista` / `esteticista` | **Somente próprios agendamentos**, pacientes (leitura), procedimentos (leitura) |

**Regra de own-only:** profissionais só acessam agendamentos onde o
profissional responsável é o próprio usuário logado. Essa verificação é
feita em cada controller sensível.

**Regra de transição de status:** cada cargo só pode definir determinados
status de agendamento — evitando, por exemplo, que um atendente finalize um
atendimento ou que um profissional cancele sem contexto.

---

## 🔌 Integrações

### 💳 Gateway de Pagamentos
- Criação de cliente e assinatura na API do gateway
- Suporte a **cartão de crédito**, **PIX** e **boleto**
- Cartão libera acesso imediatamente; PIX/boleto liberam via webhook
- Webhook dedicado processa eventos de confirmação de pagamento
- Tradução de erros do gateway para mensagens amigáveis ao usuário final
- Endpoint de consulta de status para polling do frontend

### 📧 SMTP (Nodemailer)
- Template HTML de recuperação de senha com identidade da aplicação
- Token de uso único, armazenado apenas como hash
- Envio assíncrono (não bloqueia a resposta HTTP)
- Log de sucesso/falha no console

---

## 🛡 Conformidade & Segurança

### LGPD
- **Consentimento de imagem** separado do consentimento clínico
- Finalidades distintas (clínico, marketing, pesquisa)
- Assinatura com hash, IP, user-agent e timestamp
- Revogação com motivo registrado
- Fotos podem ser marcadas individualmente quanto ao uso em marketing

### Normas sanitárias (estética)
- Lotes com validade, fornecedor e nota fiscal
- **Bloqueio de aplicação em lote vencido**
- Baixa automática de estoque ao aplicar
- **Rastreamento reverso**: dado um lote, é possível listar todos os
  pacientes que o receberam

### Segurança
- Helmet com CSP em produção
- CORS restrito a origens permitidas
- Rate limit global + limiters dedicados em autenticação
- Senha com bcrypt
- JWT com expiração configurável
- **Sessão única por usuário**
- Auditoria de todas as escritas sensíveis, com IP e payload
- Token de reset nunca armazenado em texto puro (apenas hash)

---

## 🗄 Migrations

Aplicar **em ordem** após o schema base. Os arquivos estão em
`migrations/` e cobrem, respectivamente:

1. **Schema base** — clínicas, usuários, pacientes, procedimentos,
   agendamentos, pagamentos, auditoria, tokens de reset e sessões ativas
2. **Migration 001** — prontuário clínico (odontograma, fotos, evoluções,
   pacotes, unidades, comissões)
3. **Migration 002** — conformidade de estética (produtos, lotes, aplicações,
   consentimento de imagem, receita diferida com trigger de reconhecimento)
4. **Migration 003** — consumo de estoque com vínculo a paciente/agendamento

> Consulte os arquivos individuais para o conteúdo exato.

---

## 🚢 Deploy

Recomendado: provedores gerenciados (Railway, Render, Fly.io) com PostgreSQL
gerenciado.

### Checklist de produção

- [ ] `NODE_ENV=production`
- [ ] Segredo JWT forte e único (gerado aleatoriamente)
- [ ] Origens permitidas restritas ao domínio real do frontend
- [ ] SSL ativo na conexão com o banco
- [ ] Webhook do gateway apontando para URL pública de produção
- [ ] Migrations aplicadas
- [ ] **Backup diário** do banco configurado
- [ ] Rotina de limpeza de tokens expirados (opcional)
- [ ] Monitoramento de logs do webhook do gateway

---

## 🩺 Troubleshooting

### ❌ Webhook do gateway não chega
1. Confirme que a URL pública responde (`GET /health`)
2. Verifique se o token de webhook no `.env` bate com o configurado no painel
3. Em dev, túneis públicos mudam de URL a cada restart — reconfigure o webhook
4. Consulte o histórico de entregas no painel do gateway

### ❌ Login retorna "já está logado em outro dispositivo"
- Existe uma sessão ativa em outro dispositivo para o mesmo usuário
- Faça logout no outro dispositivo, ou aguarde a limpeza automática
- Sessões expiram automaticamente após inatividade

### ❌ "Limite do plano atingido" ao criar usuário
- O plano limita profissionais **ativos** (exclui gestor/proprietário)
- Verifique a contagem de profissionais ativos da clínica
- Faça upgrade de plano ou desative colaboradores inativos

### ❌ "Lote vencido — não pode ser aplicado"
- A validade do lote já passou — cadastre um novo lote

### ❌ E-mail de recuperação não chega
- Provedores como Gmail exigem **senha de app** (não a senha normal)
- Verifique as credenciais SMTP no `.env`
- O envio é assíncrono e loga sucesso/falha no console

### ❌ Conflito de horário ao criar agendamento
- A regra considera apenas agendamentos **ativos** (cancelados/finalizados liberam o slot)
- Ajuste um dos horários para resolver o conflito

---

## 📄 Licença

Proprietária — todos os direitos reservados.

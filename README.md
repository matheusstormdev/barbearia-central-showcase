# Barbearia Central

Plataforma de gestão para barbearias: agenda por barbeiro, clientes, serviços, produtos, estoque, vendas e dashboard. Arquitetura multi-tenant, com uma única instalação atendendo várias barbearias e os dados de cada uma isolados.

> Repositório de apresentação. O código-fonte é privado.

## Problema

Barbearias costumam controlar agenda, caixa e estoque em cadernos ou planilhas separadas. Isso gera horários sobrepostos, estoque negativo e falta de visão sobre o faturamento. A plataforma junta tudo num painel e faz as operações de forma consistente.

## Funcionalidades

- Login com access token e refresh token.
- Papéis `SUPER_ADMIN`, `ADMIN` e `BARBER`.
- Clientes, serviços, produtos e barbeiros isolados por barbearia.
- Agenda com detecção de sobreposição de horário por barbeiro.
- Finalização de atendimento, venda vinculada e baixa de estoque numa única transação, sem permitir saldo negativo.
- Auditoria de movimentações.
- Dashboard e ranking calculados a partir das operações reais.
- Notificações push no navegador.
- Documentação da API em OpenAPI/Swagger.

## Arquitetura

```
Painel Next.js ─► API NestJS ─► PostgreSQL (Prisma)
                     │
                     └─ JWT com tenantId: toda consulta é filtrada pela barbearia do token
```

Decisões de engenharia:

- **Isolamento multi-tenant pelo token:** o identificador da barbearia vem do JWT e nunca do cliente, então um usuário não consegue consultar dados de outra barbearia alterando um ID na requisição.
- **Operações atômicas:** atendimento, venda e estoque são gravados na mesma transação.
- **Validação de entrada** com DTOs em todas as rotas.

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagem | TypeScript |
| Backend | NestJS, Passport/JWT, class-validator, Swagger |
| Banco de dados | PostgreSQL, Prisma |
| Frontend | Next.js, React, Tailwind CSS |
| Integrações | Web Push, armazenamento S3 compatível, WhatsApp (WAHA) |
| Infra | Docker, VPS Windows Server |
| Testes | Jest, Playwright |

## Telas

Capturas do painel em produção. A lista de conversas do WhatsApp foi desfocada para proteger os clientes.

<img src="assets/dashboard.png" alt="Dashboard" width="100%">

<img src="assets/clientes.png" alt="Clientes e WhatsApp" width="100%">

| Serviços | Estoque |
|---|---|
| <img src="assets/servicos.png" alt="Serviços"> | <img src="assets/estoque.png" alt="Estoque"> |

<img src="assets/studio-ia.png" alt="Studio IA" width="100%">

| Acesso no celular | Dashboard no celular | Serviços no celular |
|---|---|---|
| <img src="assets/login-mobile.png" alt="Acesso no celular" width="240"> | <img src="assets/dashboard-mobile.png" alt="Dashboard no celular" width="240"> | <img src="assets/servicos-mobile.png" alt="Serviços no celular" width="240"> |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio

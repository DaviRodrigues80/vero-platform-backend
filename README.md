# VERO Platform Backend

## Setup

1. Instale dependências: `npm install`
2. Inicie ambiente de desenvolvimento: `npm run start:dev`

## Estrutura

- `src/modules/auth` — Autenticação
- `src/modules/platform` — Tenants, planos, políticas
- `src/modules/tenant` — Usuários, configurações
- `src/modules/inspection` — Inspeções
- `src/modules/report` — Relatórios
- `src/modules/audit` — Auditoria
- `src/common` — Utilitários comuns
- `src/prisma` — Integração Prisma
- `src/config` — Configurações
- `test` — Testes
- `prisma` — Migrations

## Variáveis de Ambiente

Veja `.env.example` para referência.

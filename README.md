# clonehotspot — Engenharia reversa da plataforma "New Hotspot"

Estudo de engenharia reversa **autorizado pelo proprietário** da plataforma de
captive portal `hotspot.myvpn.com.br` ("New Hotspot" / Central Siga On Line),
com o objetivo de documentar a superfície completa para uma eventual reconstrução.

> ⚠️ Conteúdo sensível: dados pessoais reais (CPF, telefone, MAC, IP de clientes)
> foram **mascarados**. Nenhuma credencial é versionada. Trabalho conduzido só em
> leitura + um ciclo de escrita de teste revertido (ver docs). Mantenha este
> repositório **privado**.

## O que é a plataforma

Captive portal SaaS multi-tenant para provedores de Wi-Fi pago:
- **Frontend:** Next.js (App Router) + React.
- **Pagamentos:** Pix e cartão via **Mercado Pago** e **Asaas**.
- **Rede:** cada MikroTik (RouterOS v7) conecta a um **hub VPN (WireGuard)** da
  plataforma; o acesso do cliente é provisionado via API do hotspot (sem RADIUS).
- **Monetização:** assinatura (setup + mensal/anual por VPN) + possível comissão.

## Estrutura dos documentos

| Arquivo | Conteúdo |
|---------|----------|
| [docs/00-estudo-plataforma.md](docs/00-estudo-plataforma.md) | Visão geral, stack, painel, dashboard, fluxo de pagamento |
| [docs/01-schemas-api.md](docs/01-schemas-api.md) | Schemas e contratos de escrita (planos, vouchers) testados |
| [docs/02-portal-e-infra.md](docs/02-portal-e-infra.md) | Portal do cliente, API pública, hub VPN, config de router |
| [docs/arquitetura.md](docs/arquitetura.md) | Diagrama de componentes e fluxos ponta a ponta |
| [docs/modelo-de-dados.md](docs/modelo-de-dados.md) | Entidades e relacionamentos inferidos |
| [docs/openapi.yaml](docs/openapi.yaml) | Especificação OpenAPI dos endpoints observados |
| [docs/seguranca.md](docs/seguranca.md) | Revisão de segurança (primeira passada) |
| [docs/evidence/](docs/evidence/) | Template de script RouterOS e HTML do portal demo |

## Limite da engenharia reversa

Os documentos capturam **contratos de API, telas e fluxos** (o suficiente para
reconstruir o front-end e a superfície da API). A **lógica de servidor** —
conciliação de pagamento, webhooks das processadoras, agendador de expiração,
contabilização de banda — precisa ser reimplementada a partir desses contratos.

## Ferramentas

Capturas feitas com `rea-agents` (MCP) dirigindo um Chromium headless
(Playwright/CDP). Bundles JS proprietários e internals do Kiro não são versionados
(ver `.gitignore`).

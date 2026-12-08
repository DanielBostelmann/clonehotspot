# Engenharia reversa — Plataforma "New Hotspot" (hotspot.myvpn.com.br)

> Estudo autorizado pelo proprietário. Dados pessoais reais observados no painel
> (nomes, telefones, MACs, IPs) são **mascarados/omitidos** neste relatório.
> Credenciais nunca são registradas.

Data da coleta: sessão de análise com REA (rea-agents@7.0.0), navegador Chromium controlado.

## 1. Identificação da plataforma

- **Nome/produto:** "New Hotspot" (logo `logo-rede7.png`); conta analisada: "Central Siga On Line".
- **Versão exibida no painel:** v8.0.3
- **Descrição (meta):** "Captive portal premium com Pix automático e MikroTik RouterOS v7".
- **Domínio:** `hotspot.myvpn.com.br`
- **Suporte:** WhatsApp `+55 85 98880-5054`.

## 2. Stack técnica (observada)

- **Frontend:** Next.js (App Router). Chunks em `/_next/static/chunks/app/...`.
  Headers de resposta: `x-nextjs-cache`, `x-nextjs-prerender`, `x-nextjs-stale-time`, `x-powered-by`.
  Navegação com React Server Components (requests `?_rsc=...`).
- **Idioma:** pt-BR.
- **Pagamentos:** Mercado Pago (Pix) — visto nos logs (`provider: mercadopago`, `paymentChannel: pix`).
- **Rede/gateway:** MikroTik RouterOS v7, provisionamento de acesso por usuário hotspot.
- **Proxy/CDN na frente:** headers `via`, `alt-svc` (HTTP/3).

## 3. Autenticação

Tela `/admin/login`:
- Login por **Google OAuth**: link `GET /api/auth/google/start`.
- Login por **e-mail/senha** (form colapsado atrás do botão `.auth-email-toggle`):
  - Campo usuário: `input.auth-input[autocomplete=username]` (type=text), placeholder `admin@empresa.com`.
  - Campo senha: `input.auth-input[type=password]` (minlength 6), placeholder `Sua senha`.
  - Checkbox "Lembrar de mim"; link "Esqueceu a senha?" → `/admin/forgot-password`.
  - Submit: `button.auth-submit`.
- Endpoint de login: **`POST /api/auth/login`** (200). Após sucesso → redireciona para `/admin`.
- Checagem de sessão: **`GET /api/auth/status`**.
- Páginas públicas: `/comprar` (planos), `/termos`, `/politica-de-privacidade`.

## 4. Estrutura do painel (/admin)

Navegação lateral (sidebar):

| Item | Rota | Observação |
|------|------|-----------|
| Dashboard | `/admin` | visão operacional |
| Hotspot | (submenu/botão) | a expandir |
| Financeiro | `/admin/reports` | |
| Assinatura | `/admin/subscription` | |
| Faturas | `/admin/subscription/invoices` | |
| Tutoriais | `/admin/tutorials` | |
| Log | `/admin/logs` | |
| Atendentes | `/admin/staff` | |
| Configurações | `/admin/settings` | |

Topo: seletor de idioma "BR", toggle de som de notificações, suporte WhatsApp, botão "Sair".

## 5. API observada

| Método | Endpoint | Função |
|--------|----------|--------|
| GET  | `/api/auth/status` | estado da sessão |
| POST | `/api/auth/login` | autenticação e-mail/senha |
| GET  | `/api/auth/google/start` | início do OAuth Google |
| GET  | `/api/admin/dashboard` | métricas e listas do dashboard |
| GET  | `/api/admin/announcements/next` | próximo anúncio/aviso |
| GET  | `/api/admin/notifications` | notificações |
| GET  | `/api/admin/branding` | marca/tema da conta |
| GET  | `/api/admin/evolution` | série temporal de métricas |
| GET  | `/api/admin/finance?range=day&chartMonth=YYYY-MM` | dados financeiros (tela Financeiro) |
| GET  | `/api/admin/plans` | planos de acesso (ex.: "1 Hora") |
| GET  | `/api/admin/profile` | perfil da conta logada |
| GET  | `/api/admin/routers` | lista de RBs MikroTik |
| GET  | `/api/admin/routers/{id}/monitor` | monitoramento de um roteador |
| GET  | `/api/admin/routers/vpn-status` | status do hub VPN |
| GET  | `/api/admin/support-contact` | contato de suporte (WhatsApp) |
| GET  | `/api/super-admin/global-settings` | configurações globais (nível super-admin) |

> Observação: existe um namespace **`/api/super-admin/*`** além de `/api/admin/*`,
> indicando um papel de super-administrador acima do admin de conta.

## 5.1 Tela Configurações (`/admin/settings`)

Sub-abas: **MikroTik**, **Conta Bancária**, **Maquininhas**, **Alertas Telegram**, **Minha Conta**.

Aba MikroTik (observada):
- Gestão de RBs (RouterBoards). Conta analisada: 1 RB "Starlink", limite 1/1 redes (plano).
- RB "Starlink": portal "PIX com Cadastro + propaganda", **VPN conectada, MikroTik ROS 7.25.1**,
  rede VPN `10.200.0.148/21`, anti-compartilhamento ativo, bridge do hotspot, uptime/CPU/memória.
- Ações: "Enviar arquivos do portal direto para a RB", "Baixar arquivos ou agente da impressora",
  "Testar conexão", "Editar RB", "Editar".

Arquitetura confirmada: a plataforma opera um **hub VPN** ao qual cada MikroTik se conecta; o
provisionamento de acesso (criação/remoção de usuário hotspot) é feito por essa VPN.

## 6. Dashboard operacional (conteúdo)

Cards: Usuários online; Banda consumida (total e mês); Vendas no cartão (hoje);
Vendas no Pix (hoje); Tickets vendidos; gráfico "Vendas por status"
(CONFIRMED / EXPIRED / CANCELLED / FAILED).

Listas: "Pagamentos recentes" (planos ex.: "1 Hora" R$2 e R$5; status Pago/EXPIRED/FAILED;
cada venda com MAC/IP/usuário `pix-xxxx`) e "Logs de provisionamento" (tentativas de liberar
cliente no MikroTik).

### Fluxo de pagamento/provisionamento (inferido dos logs)

1. Cliente escolhe plano no captive portal (ex.: "1 Hora").
2. **Pré-auth:** plataforma libera o acesso no MikroTik **antes** de confirmar o pagamento,
   criando usuário `pix-xxxx`. Campos: `plan`, `dryRun`, `username`, `whatsappBlockedIp`.
3. Janela de ~3 min para confirmar o Pix; se não pago → "Pre-auth expirado ... acesso revogado".
4. Pagamento confirmado (Mercado Pago/Pix) → "acesso liberado no MikroTik".
   Campos: `plan`, `provider`, `paymentId`, `amountCents`, `paymentChannel`.
5. Expiração → "Acesso expirado — consumo: X MB".

Campos de provisionamento vistos: `mac`, `host`, `plan`, `router` (ex.: "Starlink"),
`hotspotServer` (ex.: "hotspot1").

## 5.2 Submenu "Hotspot" (grupo expansível na sidebar)

| Item | Rota | API principal |
|------|------|---------------|
| Clientes | `/admin/clients` | `GET /api/admin/clients`, `GET /api/admin/clients/history` |
| Planos | `/admin/plans` | `GET /api/admin/plans` |
| Vouchers | `/admin/vouchers` | `GET /api/admin/vouchers` |
| Base de Clientes | `/admin/client-base` | (reusa `/api/admin/clients*`) |
| PDV - Maquininhas | `/admin/point` | `GET /api/admin/point/devices`, `GET /api/admin/point/settings` |
| QR Code Wi-Fi | `/admin/wifi-qr` | `GET /api/admin/wifi-qr` |

## 5.3 Agente local (PDV / impressora)

Na tela PDV, o painel chama **`GET http://127.0.0.1:8787/printers`** — um agente
local instalado na máquina do operador (porta 8787) que expõe as impressoras
térmicas para venda de tickets. Os tutoriais citam "agente da impressora" e
"instalação da impressora".

## 6.1 Mapa completo de rotas (/admin)

```
/admin                         Dashboard
/admin/clients                 Clientes            (grupo Hotspot)
/admin/plans                   Planos              (grupo Hotspot)
/admin/vouchers                Vouchers            (grupo Hotspot)
/admin/client-base             Base de Clientes    (grupo Hotspot)
/admin/point                   PDV - Maquininhas   (grupo Hotspot)
/admin/wifi-qr                 QR Code Wi-Fi       (grupo Hotspot)
/admin/reports                 Financeiro
/admin/subscription            Assinatura
/admin/subscription/invoices   Faturas
/admin/tutorials               Tutoriais
/admin/logs                    Log
/admin/staff                   Atendentes
/admin/settings                Configurações (abas: MikroTik, Conta Bancaria,
                               Maquininhas, Alertas Telegram, Minha Conta)
/admin/login                   Login
/admin/setup                   Setup inicial (primeiro acesso)
/admin/forgot-password         Recuperação de senha
```

Páginas públicas: `/comprar`, `/termos`, `/politica-de-privacidade`.

## 6.2 Funcionalidades (confirmadas pelos tutoriais e telas)

- Cadastro e monitoramento de roteadores MikroTik via hub VPN.
- Gateways de pagamento: **Mercado Pago** e **Asaas** (banco/Pix).
- Cadastro de planos de acesso (tempo + preço).
- Modos de portal: "PIX direto sem cadastro" e "PIX com cadastro + propaganda".
- Propaganda no portal (carregamento de mídia).
- Geração de QR Code Wi-Fi.
- Vendas pela maquininha do Mercado Pago (PDV) e por impressora térmica (agente local 8787).
- Vouchers (tickets pré-gerados).
- Base de clientes / histórico.
- Atendentes (staff) com papéis.
- Alertas via Telegram.
- Anti-compartilhamento de conexão.

## 6.3 Fluxo de pagamento/provisionamento (ampliado)

| Método | Endpoint |
|--------|----------|
| GET  | `/api/admin/clients`, `/api/admin/clients/history` |
| GET  | `/api/admin/vouchers` |
| GET  | `/api/admin/point/devices`, `/api/admin/point/settings` |
| GET  | `/api/admin/wifi-qr` |
| GET  | `/api/auth/setup`, `/api/auth/resend-verification` |
| GET  | `http://127.0.0.1:8787/printers` (agente local) |

## 7. Estado do estudo e próximos passos

Concluído:
- [x] Mapeamento da tela de login e fluxo de autenticação (e-mail/senha + Google OAuth).
- [x] Login autenticado e captura do dashboard.
- [x] Navegação de todas as seções do menu e submenu "Hotspot".
- [x] Captura de `/admin/settings` (aba MikroTik).
- [x] Mapa de rotas `/admin/*` e de endpoints `/api/*`.
- [x] Identificação de stack, gateways de pagamento e arquitetura VPN/MikroTik.
- [x] Pesquisa web (sem documentação/papers públicos específicos do produto).

Pendente (se quiser aprofundar):
- [ ] Capturar o corpo das respostas JSON de cada `/api/admin/*` para documentar os
      schemas de dados (campos de cada recurso). Requer re-captura com `response_body:true`
      e leitura dos corpos — cuidado: contêm dados pessoais reais.
- [ ] Abrir as abas restantes de Configurações (Conta Bancária, Maquininhas,
      Alertas Telegram, Minha Conta) para ver os campos de configuração.
- [ ] Mapear os endpoints POST/PUT/DELETE de escrita (criar plano, editar RB etc.).
      NÃO executado por ser plataforma de produção (apenas leitura nesta sessão).
- [ ] Recuperar e desofuscar os bundles JS das telas internas para mapa client-side
      completo (requer ambiente Linux x64 + Wakaru para `recover_javascript_sources`).

## 8. Observações de segurança e privacidade

- O painel expõe dados pessoais reais de clientes finais (nome, telefone, MAC, IP).
  Mascarados/omitidos neste relatório.
- Observado no fluxo: liberação de acesso no MikroTik **antes** da confirmação do
  pagamento (pré-auth com janela de ~3 min). É uma decisão de negócio; vale avaliar
  o risco de abuso (acesso gratuito em janelas de 3 min sem pagar).
- Credenciais da conta trafegaram pelo chat e estão no `mcp.json`: **recomenda-se
  trocar a senha** ao fim do trabalho e remover o bloco `env` do `mcp.json`.
- Endpoint `/api/super-admin/global-settings` sugere um nível de acesso acima do
  admin de conta; não investigado (fora do escopo autorizado da conta).

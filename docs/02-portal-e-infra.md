# Portal do cliente final + Infraestrutura (itens A, B, C)

> Dados pessoais/sensíveis reais (CPF, telefone, endereço, IPs, MACs) mascarados.

## A. Portal do cliente final (captive portal)

- **URL pública:** `https://hotspot.myvpn.com.br/portal` (modo demonstração, sem cobrança real).
- Página **HTML autocontida** (CSS/JS inline), servida ao MikroTik — não usa chunks Next.js.
  Título "Demo Hotspot - WiFi". Templates disponíveis: v3, v4, v6, v7, v8.
- **Fluxo:** aceitar → escolher plano (carrossel) → método (PIX / CARTÃO / VOUCHER) →
  formulário (nome, WhatsApp, CPF, consentimento LGPD) → "Gerar Pix" → QR Pix → polling →
  acesso liberado no MikroTik.
- Processadoras citadas: **Asaas / Mercado Pago**.
- Modo demo é **simulado no cliente** (não chama API real).

### Parâmetros vindos do MikroTik (querystring do captive redirect)
`mac, ip, linkLogin, linkOrig, hotspotId, rb (routerId), t (tenantId)`.

### API do portal (cliente final)
| Método | Endpoint | Função |
|--------|----------|--------|
| POST | `/api/payments?t={tenant}` | cria pagamento (Pix/cartão) |
| GET | `/api/payments/status/{id}?token=` | polling; redireciona quando `session.status==='ACTIVE'` |
| POST | `/api/portal/preauth` | libera acesso no MikroTik **antes** da confirmação |
| GET | `/api/portal/active-session?mac=&t=` | sessão ativa / bloqueio |
| GET | `/api/portal/client-base` | auth por base de clientes |
| GET | `/api/portal/qr` | QR |
| POST | `/api/portal/voucher-used` | marca voucher usado |

### POST /api/payments — corpo
```
{ planId, name, phone, cpfCnpj,
  mac, ip, linkLogin, linkOrig, hotspotId, routerId, tenantId,
  paymentMethod: "pix" | "credit_card" }
```
Se `credit_card`, adiciona: `email, cardNumber, cardHolderName, cardExpiryMonth,
cardExpiryYear, cardCvv, cardPostalCode, cardAddressNumber`.
Resposta: `{ payment: { id, qrCodePayload, clientToken, preauthBlocked } }`.

### POST /api/portal/preauth — corpo
`{ paymentId, mac, ip }` → libera MikroTik na janela de pré-auth (~2-3 min).

## B. Infraestrutura (Configurações / Routers)

### Hub VPN e redes (nível plataforma)
- `vpnHubEndpoint: hotspot.myvpn.com.br`
- `vpnNetwork: 10.200.0.0/21` (RBs conectam aqui)
- `hotspotClientNetwork: 10.54.0.0/21` (IPs dos clientes finais)
- `internalSystemNetwork: 10.10.104.0/21`
- Modelos MikroTik suportados: hEX 750, hEX S 760iGS, hAP RB951, RB2011/3011/4011iGS,
  RB5009, E50UG, RB1100AHx4, OmniTik, BaseBox, CCR2004/2116/2216/1036/1072, Outros.

### Objeto Router (config de provisionamento) — campos
`id, name, host, apiPort (8728), username (@hotspot), hotspotServer (hotspot1),
hotspotMode (pix), portalTemplate (v3), routerModel, hotspotFilesInFlash,
vpnAddress, vpnIdentity, vpnVersion (7.25.1), active,
antiSharingEnabled, antiSharingAction (block), antiSharingBlockMinutes (30),
antiSharingMaxConnections (200), antiSharingMinMismatchPackets, antiSharingMinConsecutiveCycles,
portalPixEnabled, portalCardEnabled, portalVoucherEnabled, clientBaseEnabled,
pixPaymentTimeoutMinutes (2), pixAbuseProtectionEnabled, pixAbuseBlockMinutes (240),
pixAbuseMaxUnpaid (2), preauthWhatsappBlock,
portalAdvertisementImages, portalAdvertisementDurationSeconds,
instagramProfileUrl, instagramPaywallEnabled, instagramAccessDurationMin,
courtesyAccessDurationMin, courtesyCooldownHours, courtesyPaywallEnabled,
portal6Background, portal8PixMode, portal8PlanLayout, portalSyncedTemplate, portalSyncedAt`

### VPN status
`GET /api/admin/routers/vpn-status` → `{statuses:{<routerId>:{hasVpn, connected, endpoint, duplicateAlert}}}`

### RBAC confirmado
`GET /api/super-admin/global-settings` → **403** `{"error":"Acesso exclusivo de super administrador."}`.
A conta é admin de tenant, não operador da plataforma.

## C. Schemas de leitura (apenas chaves; PII mascarada)

### GET /api/admin/profile
`companyName, cpfCnpj*, phone*, address*, cep*, addressNumber*, complement*,
neighborhood*, city, state, adminName, email` (* sensível).

### GET /api/admin/finance?range=day
`mode, range, routers[], grossCents, confirmedCents, pendingCents, overdueCents,
counts, ticketCents, inadimplenciaPct, deltas, channelCents, channelDeltas,
annualOverview, receivablesOverview, todayOverview, monthOverview, topPlans,
series[]{name,recebidos,emitidos,confirmados,aguardando,vencidos,pix,cartao,voucher,dinheiro},
donut[]{key,label,value}, items`

### GET /api/admin/subscription (cobrança SaaS da plataforma ao tenant)
`billingModel, commissionBasisPoints, commissionStartsAt, dueDay, routerLimit, routersUsed,
available[]{id,name,setupCents,monthlyCents,semiannualCents,annualCents,vpnLimit,
pricingFamily,maxQuantity,billingMode,fixedTermDays,provider,promoMonthlyCents,
firstPaymentDiscountPercent,tiers,...},
invoices[]{id,amountCents,kind,billingCycle,method,status,pixPayload,pixImage,invoiceUrl,
providerId,dueDate,paidAt,coversUntil,...},
subscriptions[]{id,activatedAt,billingCycle,expiresAt,quantity,capacity,assignedRouters,...},
trial, purchaseGuard`
> Monetização da plataforma: taxa de setup + mensal/semestral/anual por VPN/router,
> possivelmente + comissão (`commissionBasisPoints`) sobre transações.

### GET /api/admin/clients
`{ routers[]{id,name,active}, clients[] }` (clients com PII quando houver).

### GET /api/admin/staff
Array de atendentes (cada ação do sistema registra `createdByStaff{id,name,email}`).

## Endpoints auxiliares já conhecidos
- Vouchers: `/sync`, `/expire`, `/print-direct` (POST); agente local `127.0.0.1:8787/printers`.
- Público (fluxo /comprar da plataforma): `/api/public/checkout`, `/checkout/status`,
  `/api/public/cep`, `/api/public/funnel`, `/api/public/promo/lead`, `/api/public/subscription-plans`.

## Lacunas remanescentes para clone 100%
- Implementação **server-side** (não capturável por RE): geração do Pix nas processadoras,
  webhooks de confirmação, scripts RouterOS de provisionamento, contabilização de banda,
  lógica anti-compartilhamento, agendador de expiração.
- `/api/super-admin/*` (painel do operador) — sem acesso nesta conta.
- Abas de Configurações não abertas individualmente (Conta Bancária, Alertas Telegram) —
  endpoints de leitura podem ser capturados sob demanda.
- Agente de impressão local (binário `hotspot-print-agent-hprt-v3.zip`) — componente à parte.

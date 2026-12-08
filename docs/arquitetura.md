# Arquitetura — New Hotspot

## Componentes

```
┌─────────────────┐     Wi-Fi      ┌──────────────────────┐
│ Dispositivo do  │───────────────▶│  MikroTik RouterOS v7 │
│ cliente final   │  (rede 10.54)  │  hotspot + bridge-pix │
└─────────────────┘                └──────────┬───────────┘
        │ redirect captive                     │ VPN WireGuard
        │ (?mac&ip&linkLogin&hotspotId&rb&t)   │ (rede 10.200.0.0/21)
        ▼                                      ▼
┌──────────────────────────────────────────────────────────┐
│           Plataforma  hotspot.myvpn.com.br                 │
│  Next.js (App Router)  +  API /api/*  +  Hub VPN           │
│                                                            │
│  Portal cliente (/portal, template v3-v8)                  │
│  Painel admin (/admin/*)   Super-admin (/api/super-admin)  │
└───────┬───────────────────────────────────┬───────────────┘
        │                                   │
        ▼                                   ▼
┌───────────────┐                   ┌──────────────────┐
│ Mercado Pago  │                   │ Asaas            │
│ (Pix/cartão/  │                   │ (Pix/boleto)     │
│  maquininha)  │                   └──────────────────┘
└───────────────┘
        ▲
        │ agente local (127.0.0.1:8787) — impressora térmica / PDV
┌───────────────┐
│ PC do operador│
└───────────────┘
```

## Redes (nível plataforma)

| Rede | Faixa | Uso |
|------|-------|-----|
| VPN hub | `10.200.0.0/21` | túnel WireGuard das RBs ao hub (`hotspot.myvpn.com.br`) |
| Clientes hotspot | `10.54.0.0/21` | IPs dos dispositivos dos clientes finais |
| Sistema interno | `10.10.104.0/21` | infraestrutura interna |

## Fluxo 1 — Compra de acesso pelo cliente (Pix)

1. Dispositivo conecta no Wi-Fi → MikroTik retém e redireciona ao portal
   (`/portal?mac=&ip=&linkLogin=&linkOrig=&hotspotId=&rb=&t=`).
2. Portal consulta `GET /api/portal/active-session` (sessão/bloqueio).
3. Cliente escolhe plano + método e preenche nome/WhatsApp/CPF + consentimento.
4. `POST /api/payments?t={tenant}` → cria cobrança na processadora
   (Mercado Pago/Asaas) → retorna `{payment:{id, qrCodePayload, clientToken}}`.
5. (Opcional) `POST /api/portal/preauth {paymentId,mac,ip}` libera o acesso no
   MikroTik **antes** da confirmação (janela `pixPaymentTimeoutMinutes`, ~2 min).
6. Portal faz polling `GET /api/payments/status/{id}` até `session.status=ACTIVE`.
7. Backend provisiona o usuário no hotspot via VPN; cliente é redirecionado ao
   `linkLogin` do MikroTik para conectar.
8. Expiração do tempo/dados remove o usuário da RB e do sistema.

## Fluxo 2 — Pré-auth e proteção anti-abuso

- Pré-auth libera antes de pagar; se não confirmar em N minutos → revoga.
- `pixAbuseProtectionEnabled`: após `pixAbuseMaxUnpaid` (2) não-pagos, bloqueia
  por `pixAbuseBlockMinutes` (240). `preauthWhatsappBlock` bloqueia por WhatsApp.
- Anti-compartilhamento: regra `mangle antishare-guard` + `connection-limit` no
  RouterOS (`antiSharingMaxConnections` 200, bloqueio de 30 min).

## Fluxo 3 — Provisionamento de uma RB (onboarding)

1. Admin cadastra a RB em `/admin/settings` (aba MikroTik).
2. Plataforma gera um **script RouterOS** (client-side, template no bundle) que:
   - cria `bridge-hotspot-pix`, IP gateway, `pool-hotspot-pix`, DHCP server/network;
   - NAT masquerade; firewall connection-limit; mangle `antishare-guard`;
   - perfil hotspot `hsprof-pix` (`dns-name=wifi.com`, `login-by=http-chap,http-pap,cookie,mac-cookie`, `http-cookie-lifetime=30d`, `use-radius=no`);
   - servidor hotspot na bridge; walled-garden liberando o portal (+ Instagram opcional);
   - túnel **WireGuard** para o hub VPN.
   (Ver `docs/evidence/routeros-script-template.txt`.)
3. RB conecta ao hub; status em `GET /api/admin/routers/vpn-status`.
4. Arquivos do portal (template v3-v8) são enviados para a RB (`html-directory`).

## Autenticação / papéis

- Login admin: e-mail/senha (`POST /api/auth/login`) ou Google OAuth
  (`/api/auth/google/start`); sessão por cookie; estado em `/api/auth/status`.
- Papéis: `owner`, staff com `staffPermissions`; `isSuperAdmin` (operador da
  plataforma) separado, via `/api/super-admin/*`.

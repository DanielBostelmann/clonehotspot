# Schemas das APIs (/api/admin/*)

> Dados reais mascarados. IDs no formato CUID. Arquitetura multi-tenant (campo `tenantId`).

## GET /api/admin/plans

Resposta: `{ "plans": Plan[], "routers": RouterRef[] }`

### Objeto Plan

| Campo | Tipo | Exemplo | Notas |
|-------|------|---------|-------|
| id | string (cuid) | "cmwcp94560csg..." | |
| tenantId | string (cuid) | | tenant dono |
| name | string | "1 Hora" | |
| description | string | "40 Mbps download" | |
| priceCents | number | 200 | preço em centavos (R$2,00) |
| durationMin | number | 60 | duração em minutos |
| downloadKbps | number | 40000 | limite download |
| uploadKbps | number | 20000 | limite upload |
| deviceLimit | number | 1 | dispositivos simultâneos |
| validityDays | number\|null | null | validade (planos por dia) |
| planType | string | "time" | "time" (tempo) / provável "data" |
| dataLimitMb | number\|null | null | franquia de dados |
| cardColor | string (hex) | "#22d3ee" | cor do card no portal |
| badge | string | "Popular" / "Melhor valor" | selo |
| featured | boolean | | destaque |
| isCourtesy | boolean | | plano cortesia (grátis) |
| showOnPortal | boolean | | exibir no portal |
| showSpeedOnPortal | boolean | | exibir velocidade |
| networkScope | string | "all" | escopo de rede/roteadores |
| active | boolean | | ativo |
| position | number | 0 | ordenação |
| archivedAt | date\|null | | arquivamento (soft delete) |
| createdAt / updatedAt | date | | |
| routerAccesses | array | [] | acessos por roteador |
| routerIds | array | [] | roteadores vinculados |

### RouterRef (em `routers`)
`{ id: cuid, name: string, active: boolean }` — ex.: `{ "Starlink", active:true }`

Planos atuais da conta: "1 Hora" (R$2/60min), "3 Horas" (R$7/180min, badge Popular),
"10 Horas" (R$10/600min, badge Melhor valor).

---

## Contratos de ESCRITA (testados — escopo criar→ler→excluir)

### POST /api/admin/plans — criar plano
- Corpo: objeto Plan sem `id/tenantId/timestamps` (o servidor deriva).
  Campos enviados no teste: `name, description, priceCents, durationMin,
  downloadKbps, uploadKbps, deviceLimit, planType, networkScope, cardColor,
  badge, featured, isCourtesy, active, showOnPortal, showSpeedOnPortal`.
- Resposta: **201 Created**, corpo `{ "plan": { ...objeto completo com id... } }`.
- `position` é atribuído pelo servidor (novo plano recebeu `position: 1`).

### DELETE /api/admin/plans/{id} — excluir plano
- Resposta: **200 OK**, corpo `{ "ok": true, "archivedAt": "<ISO>" }`.
- **Soft delete**: marca `archivedAt` (não remove fisicamente); o plano some
  da listagem `GET /api/admin/plans`.

> Teste executado e revertido: plano "TESTE-RE-APAGAR" (id cmxe4zsmj...) criado
> com `active:false`/`showOnPortal:false` (invisível no portal), lido de volta, e
> excluído. Listagem final voltou aos 3 planos originais. Nenhum resíduo ativo.

Padrão REST inferido para os demais recursos (a confirmar caso a caso):
`GET /api/admin/<recurso>` (listar), `POST /api/admin/<recurso>` (criar, 201),
`PUT/PATCH /api/admin/<recurso>/{id}` (editar), `DELETE /api/admin/<recurso>/{id}`
(excluir/arquivar).

---

## GET /api/admin/vouchers

Resposta: `{ routers[], plans[], vouchers[], batches[], settings }`
- `settings`: `{ voucherAuthMode: "code_only", voucherDefaultPassword: "newhotspot" }`
- `routers[]`: `{ id, name, hotspotServer, active }`

### Objeto Voucher (do POST de geração)
`id, tenantId, routerId, planId, createdByStaffId, username (código 7 chars),
password, authMode ("code_only"), status ("unused"|"used"|"expired"),
usedAt, mac, deviceName, batchId, saleOrigin ("manual"), isCourtesy,
provisioned (bool — se já empurrado ao MikroTik), createdAt,
plan{...}, router{name, portalTemplate}, createdByStaff{id,name,email}`

### Endpoints de voucher (do bundle da página)
| Método | Endpoint | Função |
|--------|----------|--------|
| GET | `/api/admin/vouchers?routerId=&status=` | listar/filtrar |
| POST | `/api/admin/vouchers` | gerar lote |
| DELETE | `/api/admin/vouchers/{id}` | excluir (remove da RB também) |
| POST | `/api/admin/vouchers/sync` | sincronizar com a RB |
| POST | `/api/admin/vouchers/expire` | expirar |
| POST | `/api/admin/vouchers/print-direct` | impressão direta |

### POST /api/admin/vouchers — gerar (TESTADO)
Body: `{ routerId, planId, quantity, prefix?, voucherAuthMode, voucherDefaultPassword }`
- Validações client: exige `planId`; se `code_only`, exige `voucherDefaultPassword`.
- Resposta: `{ ok:true, count, provisioned, settings, vouchers:[Voucher] }`.
- Código gerado: 7 caracteres, sem 0/1/o/i/l.

### DELETE /api/admin/vouchers/{id} — excluir (TESTADO)
- Resposta: `{ ok:true }`. **Hard delete** (voucher some de fato; lista volta a 0).

> Ciclo testado e revertido: gerado 1 voucher (plano "1 Hora", qtd 1), lido na
> resposta, excluído por id. Readback: 0 vouchers, 0 lotes. Sem resíduo.
> O voucher foi criado com `provisioned:false` (não empurrado ao MikroTik, pois
> o agente de impressão local não estava presente).

## GET /api/admin/point/settings (PDV)
`{ cardEnabled, pixEnabled, cashEnabled, canEdit }` — toggles de meios de pagamento.

## GET /api/admin/point/devices (PDV)
`{ saved[], routers[], mpDevices[], fetchError }` — maquininhas Mercado Pago.
Nesta conta: `fetchError: "Mercado Pago nao configurado."`.

## GET /api/admin/wifi-qr
`{ name, logoUrl, ssid, security ("nopass"|...), hasSavedPassword }` — config do QR Wi-Fi.

## Observações sobre semântica de delete
- **Planos**: soft delete (`archivedAt` preenchido; some da lista).
- **Vouchers**: hard delete (removido de fato, e também da RB MikroTik).

## Distinção de papéis (staff)
O voucher retornou `createdByStaff{ id, name, email }`, confirmando vínculo de
cada ação a um atendente. Existe o recurso `/admin/staff` (Atendentes) e o
namespace `/api/super-admin/*` (não investigado).

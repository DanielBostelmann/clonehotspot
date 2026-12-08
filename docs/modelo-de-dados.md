# Modelo de dados (inferido)

Inferido dos payloads observados. IDs são CUID. Tudo é escopado por `tenantId`
(multi-tenant). Campos marcados `?` são opcionais/anuláveis.

## Entidades e relacionamentos

```
Tenant (1) ─┬─(N) Plan
            ├─(N) Voucher ──(N:1) Plan, Router
            ├─(N) Router (RB MikroTik)
            ├─(N) Client / ClientBase
            ├─(N) Payment ──(N:1) Plan, Router ; (1:1?) Session
            ├─(N) Staff
            ├─(N) Subscription ──(N:1) SubscriptionPlan ; (N) Invoice
            └─(1) Profile / Settings

Router (1) ─(N) HotspotUser/Session (provisionado via VPN)
SubscriptionPlan (1) ─(N) Subscription
```

## Tenant
`id, companyName, cpfCnpj, phone, address, cep, addressNumber, complement,
neighborhood, city, state, adminName, email` (dados em `/api/admin/profile`).

## Plan
`id, tenantId, name, description, priceCents, durationMin, downloadKbps,
uploadKbps, deviceLimit, validityDays?, planType ("time"|…), dataLimitMb?,
cardColor, badge, featured, isCourtesy, showOnPortal, showSpeedOnPortal,
networkScope, active, position, archivedAt?, createdAt, updatedAt,
routerAccesses[], routerIds[]`

## Voucher
`id, tenantId, routerId, planId, createdByStaffId, username (código 7 chars),
password, authMode ("code_only"), status ("unused"|"used"|"expired"), usedAt?,
mac?, deviceName?, batchId, saleOrigin ("manual"|…), isCourtesy, provisioned,
createdAt`  — agrupados em `batches`. Config: `voucherAuthMode`,
`voucherDefaultPassword`.

## Router (RB MikroTik)
`id, tenantId, name, logoUrl?, host, apiPort (8728), username (@hotspot),
hotspotServer, hotspotMode ("pix"), portalTemplate ("v3".."v8"), routerModel,
hotspotFilesInFlash, active, vpnAddress, vpnIdentity, vpnVersion, vpnUptime,
vpnLastSeen,
antiSharingEnabled, antiSharingAction, antiSharingBlockMinutes,
antiSharingMaxConnections, antiSharingMinMismatchPackets,
antiSharingMinConsecutiveCycles,
portalPixEnabled, portalCardEnabled, portalVoucherEnabled,
clientBaseEnabled, clientBasePlanId?,
pixPaymentTimeoutMinutes, pixAbuseProtectionEnabled, pixAbuseBlockMinutes,
pixAbuseMaxUnpaid, preauthWhatsappBlock,
portalAdvertisementImages?, portalAdvertisementDurationSeconds,
instagramProfileUrl?, instagramPaywallEnabled, instagramAccessDurationMin,
instagramCooldownHours,
courtesyAccessDurationMin, courtesyCooldownHours, courtesyPaywallEnabled,
portal6Background, portal8PixMode, portal8PlanLayout,
portalSyncedTemplate, portalSyncedAt, createdAt`

## Payment (criado pelo portal)
Entrada: `planId, name, phone, cpfCnpj, mac, ip, linkLogin, linkOrig, hotspotId,
routerId, tenantId, paymentMethod ("pix"|"credit_card")` (+ campos de cartão).
Saída: `payment{ id, qrCodePayload, clientToken, preauthBlocked, ... }`.
Logs de provisionamento referenciam: `provider ("mercadopago"|"asaas"),
paymentId, amountCents, paymentChannel ("pix"), plan`.

## Session (acesso do cliente no MikroTik)
`status ("ACTIVE"|…)`, vinculada a MAC/IP/usuário (`pix-xxxx`), início e
expiração; consumo de banda contabilizado.

## Staff
Array; cada ação registra `createdByStaff{ id, name, email }`. Papel `owner` +
`staffPermissions`.

## SubscriptionPlan (cobrança SaaS da plataforma ao tenant)
`id, name, setupCents, monthlyCents, semiannualCents, annualCents, vpnLimit,
pricingFamily, maxQuantity, description, icon, color, featured, badgeLabel,
active, billingMode, fixedTermDays, provider, visibility, showOnPurchase,
sortOrder, promoMonthlyCents?, promoSemiannualCents?, promoAnnualCents?,
firstPaymentDiscountPercent, tiers[], createdAt, updatedAt`

## Subscription / Invoice
`Subscription{ id, activatedAt, billingCycle, cancelRequestedAt?, expiresAt,
quantity, pendingQuantity, extraRouters, extraRoutersMonthlyCents, capacity,
assignedRouters[], subscriptionPlan, invoice }`
`Invoice{ id, tenantId, subscriptionPlanId, amountCents, kind, billingCycle,
method, status, creationSource, dueDate, paidAt?, providerId?,
providerSubscriptionId?, pixPayload?, pixImage?, invoiceUrl?, description,
quantity, extraRouters, coversUntil, createdAt, updatedAt }`
Nível conta: `billingModel, commissionBasisPoints, commissionStartsAt, dueDay,
routerLimit, routersUsed`.

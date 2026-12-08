# Revisão de segurança — primeira passada

Avaliação autorizada, conduzida em leitura + testes não destrutivos. Esta é uma
**primeira passada** por observação; não substitui um pentest dedicado.

## Pontos positivos (confirmados)

- **Autenticação exigida:** `GET /api/admin/*` sem sessão retorna
  `401 {"error":"Nao autorizado"}` (testado em dashboard e profile).
- **RBAC entre papéis:** `GET /api/super-admin/global-settings` com sessão de
  admin de tenant retorna `403 "Acesso exclusivo de super administrador."`.
  O payload do layout expõe `isSuperAdmin:false, role:"owner"`.
- **HTTPS + HSTS/HTTP3** na borda (headers `via`, `alt-svc`).
- **Consentimento LGPD** explícito no portal antes de coletar CPF/telefone.
- **Proteção anti-abuso de Pix:** bloqueio após N não-pagos
  (`pixAbuseMaxUnpaid`/`pixAbuseBlockMinutes`) e bloqueio por WhatsApp.
- **Anti-compartilhamento** no RouterOS (connection-limit + mangle guard).

## Pontos de atenção (verificar)

1. **CSRF nas rotas de escrita.** As operações `POST`/`DELETE` em `/api/admin/*`
   funcionaram apenas com o cookie de sessão, sem token anti-CSRF observado.
   → Confirmar o atributo `SameSite` do cookie de sessão. Se não for
   `Lax`/`Strict`, há risco de CSRF. Recomenda-se `SameSite=Lax`+ token em
   operações sensíveis.
2. **Isolamento entre tenants (IDOR) — NÃO testado.** Todos os recursos são
   escopados por `tenantId`, mas não validei se o backend impede acessar/editar
   um recurso de outro tenant por ID (ex.: `DELETE /api/admin/plans/{idDeOutro}`).
   Testar isso exige IDs reais de outro tenant e exporia dados de terceiros;
   deve ser feito de forma controlada com **dois tenants próprios de teste**.
   É o teste de maior prioridade para um SaaS multi-tenant.
3. **Pré-auth libera antes do pagamento.** `POST /api/portal/preauth` concede
   acesso ao MikroTik na janela `pixPaymentTimeoutMinutes` (~2 min) antes de
   confirmar. Avaliar abuso (acessos curtos recorrentes sem pagar); hoje mitigado
   por anti-abuso, mas vale medir o teto de exposição.
4. **Auth do hotspot por cookie/MAC (30 dias).** `login-by=...,cookie,mac-cookie`
   com `http-cookie-lifetime=30d`. MAC é falsificável; o anti-share reduz, mas o
   cookie longo + MAC amplia a janela de reuso indevido de uma sessão paga.
5. **Exposição de PII no painel.** Dashboard/clientes/logs expõem nome, CPF,
   telefone, MAC e IP de clientes finais. Garantir controle de acesso por papel
   (staff vs owner) e minimização/retenção conforme LGPD.
6. **`t` (tenantId) na querystring do checkout público.** `POST /api/payments?t=`
   confia no tenant vindo do cliente. Validar que valores/planos são sempre
   reconferidos no servidor pelo tenant+plano (não confiar em `priceCents`/IDs
   enviados pelo cliente) para evitar adulteração de valor.
7. **Dados de cartão trafegam pela API própria.** O portal envia
   `cardNumber/cardCvv` para `POST /api/payments`. Confirmar que é repassado
   diretamente à processadora (tokenização) e nunca armazenado — requisito PCI.

## Testes sugeridos (próxima fase, controlada)

- IDOR/tenant-isolation com dois tenants de teste próprios (ler/editar/excluir
  cruzado deve falhar).
- Inspeção dos atributos do cookie de sessão (`HttpOnly`, `Secure`, `SameSite`).
- Adulteração de preço/plano no `POST /api/payments` (deve ser rejeitada).
- Rate limiting em login e em `POST /api/payments`.
- Força/expiração do `clientToken` do polling de pagamento.

> Nenhum teste destrutivo ou contra dados de terceiros foi executado nesta passada.

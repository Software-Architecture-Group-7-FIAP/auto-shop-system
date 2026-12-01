# JWKS public endpoint verification (#219)

This note records **HTTP status and `kid` only**. Never paste JWK material or tokens here.

## Terraform-published paths (custom domain enabled)

`infra/aws/domain.tf` maps API Gateway stages `hml` and `prd` under `base_path = each.key` on `var.api_domain_name`. With `jwks_get` on the API root, the stage-prefixed URLs are:

| Stage | Expected JWKS URL |
| --- | --- |
| HML | `https://api.oficina-workshop.com.br/hml/.well-known/jwks.json` |
| PRD | `https://api.oficina-workshop.com.br/prd/.well-known/jwks.json` |

## Kubernetes overlays today

| Overlay | `CUSTOMER_JWT_JWKS_URL` |
| --- | --- |
| Staging (HML) | `https://api.oficina-workshop.com.br/.well-known/jwks.json` (no `/hml` prefix — confirm who serves the domain root before changing) |
| Production (PRD) | `https://api.oficina-workshop.com.br/prd/.well-known/jwks.json` |

Issuer and audience stay shared per ADR-0072; stage isolation depends on distinct JWKS key sets (`kid`), not on `aud`.

## Out-of-band probe (2026-11-20, no live session)

| URL | HTTP | `kid` (if any) |
| --- | --- | --- |
| `https://api.oficina-workshop.com.br/.well-known/jwks.json` | 503 | (unavailable) |
| `https://api.oficina-workshop.com.br/hml/.well-known/jwks.json` | 404 | (unavailable) |
| `https://api.oficina-workshop.com.br/prd/.well-known/jwks.json` | 404 | (unavailable) |

None of the URLs returned a usable document in this probe. Do **not** point production at the HML root URL: that would make PRD pods trust HML keys.

## Closure checklist (#219)

In an authorized window with HML and PRD active:

1. Re-run the three URLs above; record HTTP and `kid` only in this table or the GitHub issue.
2. If `/prd/.well-known/jwks.json` is still 404, fix `enable_custom_domains`, stage `prd`, or base path mapping — not the production ConfigMap alone.
3. If HML should use `/hml/...`, update the staging overlay only after the Terraform path returns 200 with the expected `kid`.
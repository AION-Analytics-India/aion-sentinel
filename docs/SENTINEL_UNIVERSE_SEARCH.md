# Sentinel full-universe search and company detail API

Public product documentation, synchronized with https://aionanalytics.in/models/sentinel on 6 December 2026.

Sentinel is a proprietary hosted forensic-accounting and company-analysis system for qualified human review. This document describes public request routes, not private scoring methodology, model weights, or a guaranteed subscriber integration.

## Daily searchable projection

The **Top 200 is not an on-demand search limit**. Each daily published snapshot counts its searchable company identities, those with model-score detail and a rule classification, and those that return identity or publication status only. The ranked proactive feed is a separate view of up to 200 records. Any covered identity can be searched by an authorized subscriber; company-detail requests follow the plan allowance. The covered total changes between daily runs as companies list or delist, identities are resolved, source coverage changes and publication eligibility is applied. There is no claim of complete NSE-listed issuer coverage or of unlimited request volume.

Search has no arbitrary result-count cap. This does not mean unlimited request volume, unrestricted enumeration rights, or unlimited company-detail allowance.

Being outside the daily Top 200 does not mean ROUTINE. Status-only, missing information, unscored, no flagged concern, and cleared after independent human review are not interchangeable.

## Public gateway contract

| Method | Route | Function |
| --- | --- | --- |
| GET | `/api/v1/sentinel/search/universe?q=...` | Search the covered company identities |
| GET | `/api/v1/sentinel/company/{identifier}` | Request available company details or identity/publication status |

Both routes require an `X-API-Key` request header. The **public gateway does not expose `/v1/...` aliases** for these routes. Do not construct an alternative prefix from internal service documentation.

### Illustrative requests

The following examples demonstrate request construction only. Keep your key outside source code and public logs.

```sh
# Set SENTINEL_API_KEY through your secret manager or session environment.
curl --get 'https://aionanalytics.in/api/v1/sentinel/search/universe' \
  --data-urlencode 'q=<ticker, company name or CIN>' \
  -H "X-API-Key: ${SENTINEL_API_KEY}"
```

```sh
# Replace the placeholder with a valid identifier from an authorized lookup.
curl 'https://aionanalytics.in/api/v1/sentinel/company/IDENTIFIER' \
  -H "X-API-Key: ${SENTINEL_API_KEY}"
```

No response JSON shape, pagination scheme, rate-limit header, or status-code catalogue is asserted here; a request without a key is refused. Confirm schemas and entitlements against the actual provisioned contract before integration.

## Scope and responsible use

Sentinel surfaces dated public-company financial and relationship evidence for human research. Neither a ranking nor absence from a radar constitutes a fraud determination, credit rating, investment recommendation, indication of innocence, or conclusion about future performance. Source coverage and fiscal periods vary.

This documentation does not grant API credentials, access beyond a plan, permission to redistribute data, or access to proprietary models and methodology.

- Product and coverage: https://aionanalytics.in/models/sentinel
- Existing plans and access: https://aionanalytics.in/apis
- Repository overview: https://github.com/AION-Analytics-India/aion-sentinel
- Institutional enquiries: https://aionanalytics.in/contact

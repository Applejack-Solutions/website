# DNS backup — applejacksolutions.com

Captured 2026-11-29 (≈9:45 PM ET) from Squarespace Domains → DNS Settings, **before** switching `www` to Cloudflare Pages.
Registrar & DNS host: Squarespace. Live nameservers (per dns.google): dns1–4.p01.nsone.net, ns01–04.squarespacedns.com.

To roll back: re-add the "Squarespace Defaults" preset (Squarespace → Domains → DNS → Add Preset → Squarespace Defaults),
or add the four A records and the www CNAME below as custom records, and remove the www → pages.dev CNAME / domain forwarding.

## Squarespace Defaults preset (DELETED in this change)
| Type  | Name | TTL   | Data                    |
|-------|------|-------|-------------------------|
| A     | @    | 4 hrs | 198.185.159.144         |
| A     | @    | 4 hrs | 198.185.159.145         |
| A     | @    | 4 hrs | 198.49.23.144           |
| A     | @    | 4 hrs | 198.49.23.145           |
| CNAME | www  | 4 hrs | ext-sq.squarespace.com  |

## Squarespace Domain Connect preset (unchanged)
| Type  | Name            | TTL  | Data                                     |
|-------|-----------------|------|------------------------------------------|
| CNAME | _domainconnect  | 1 hr | _domainconnect.domains.squarespace.com   |

## Zoho Mail preset (unchanged — email)
| Type | Name | Priority | TTL   | Data         |
|------|------|----------|-------|--------------|
| MX   | @    | 10       | 4 hrs | mx.zoho.com  |
| MX   | @    | 20       | 4 hrs | mx2.zoho.com |
| MX   | @    | 50       | 4 hrs | mx3.zoho.com |

## Custom records (unchanged — Zoho)
| Type  | Name             | TTL   | Data |
|-------|------------------|-------|------|
| CNAME | mail             | 4 hrs | business.zoho.com |
| CNAME | zb14746651       | 4 hrs | zmverify.zoho.com |
| TXT   | @                | 4 hrs | v=spf1 include:zohomail.com ~all |
| TXT   | zoho._domainkey  | 4 hrs | k=rsa; t=y; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCW/nDtY7FGTc02SMI/ziiPBGxJnPCR2tiAshQ83e2H+NhLL+p3bAsZdr7FkLkWm8Sh+D5717TKtEQ5cLLOIVD+f/XDgCuEtklyJilFF+zOSBTNmwNnpEkBBdGjKfX6O2uWxK8aXDjwccyBLE2tTvBKLoV9Hr3jBOw7498N4qeiSwIDAQAB |
| TXT   | zoho2._domainkey | 4 hrs | v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCnpgXOFSb0E3DNoY9Bzp0p5nMc0SZpkCKRrO2CxPlYfWJZK8KMYt10NhZ5IrUzuoA9fxW6eFdlLHchsKrs87Hl+pUH6LHgkxeKvns2FkfUIGtQ8XCLmpOdJFLBPHzBLsd4XD5GASTkYqCpTuXNbLSknYjFTQJMzjxloKHra3wyuwIDAQAB |

## Setup applied 2026-11-29 (done)
- Deleted preset "Squarespace Defaults" (table above).
- Added custom record: CNAME `www` → `website-59m.pages.dev` (Cloudflare Pages project "website").
- Added domain forwarding `applejacksolutions.com` → `https://www.applejacksolutions.com` (302, keep paths).
  Squarespace auto-created preset "Squarespace Domain Forwarding": A @ 198.185.159.144 / .145, 198.49.23.144 / .145.
- Verified: www.applejacksolutions.com serves the site over HTTPS; bare domain redirects to www.

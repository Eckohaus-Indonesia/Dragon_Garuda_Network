# Dragon & Garuda Network

Cross-border API + CDN framework to improve digital access for ticketing and itineraries between **China ↔ Indonesia**.

---


## Overview  
The Dragon & Garuda Network is a **two-way consumer bridge** between **China and Indonesia**, starting with **tourism ticketing and itineraries**:  
- **China → Indonesia**: Wanda theme parks sold to Indonesian consumers.  
- **Indonesia → China**: National Parks (Komodo, Raja Ampat, Bromo, etc.) sold to Chinese consumers.  

It uses **CDN-first architecture**:  
- **Aliyun/Tencent CDN** for China delivery.  
- **Telkomsigma/CDNetworks/Cloudflare** for Indonesian delivery.  
- Neutral origins (GitHub Pages, later Jakarta & China buckets).  
- Payment integration: **Alipay/WeChat Pay** (CN) ↔ **OVO/DANA/GoPay/Midtrans** (ID).

---

## Current Focus
- Wanda Theme Parks (China) ⇄ Indonesian National Parks
- Prototype: mock APIs (`/itinerary`, `/availability`, `/book`, `/order`)
- Tech stack: Aliyun CDN (China) + Indonesian CDN providers (Telkomsigma, Digiserve, CDNetworks)

---

## Development Stages
1. **Prototype** – Mock APIs + sandbox payments (Midtrans/WeChat).
2. **Pilot** – OTA integrations (Trip.com, Traveloka).
3. **Scale-up** – Direct partner APIs, localized payments.
4. **Mature ops** – Cancel/refund endpoints, analytics, dashboards.

---

## Future Scope
The same methodology can expand across APAC (Korea, Japan, Taiwan, Singapore, Hong Kong, Australia/NZ).  
See [`docs/apac_expansion.md`](docs/apac_expansion.md) for details.

---

## Cost/Time Matrix

| Stage       | Infra setup                                                   | CDN subscriptions                                  | Origin hosting                          | API integration                                          | Cost (monthly) | Time to set up | What you can demo |
|-------------|---------------------------------------------------------------|---------------------------------------------------|-----------------------------------------|----------------------------------------------------------|----------------|----------------|-------------------|
| **Prototype** | GitHub Pages (2 repos: Wanda-facing & Parks-facing)           | Aliyun CDN (CN dev tier) + CDNetworks/Cloudflare (ID dev tier) | Origin = GitHub repos (mock JSON + HTML) | Mock APIs (`/itinerary`, `/availability`, `/book`) + sandbox payments (Midtrans/WeChat) | ~$40–70        | 1–2 weeks      | End-to-end flow with cached itineraries, simulated bookings, payments in sandbox |
| **Pilot**   | Add lightweight VM or S3 bucket in Jakarta (Telkomsigma or Singapore fallback) | Same CDNs                                          | GitHub + 1 VM (Jakarta/Singapore)       | Plug in OTA APIs (Trip.com/Fliggy for Wanda; Traveloka/Tiket.com for Parks) | ~$100–150      | 4–6 weeks      | Real ticket availability via OTA APIs, live test bookings, local + global CDN performance |
| **Scale-up** | Dual origins: CN (Aliyun OSS) + ID (Telkomsigma DC); optional failover in Singapore | Aliyun/Tencent CDN (China) + Telkomsigma/CDNetworks CDN (Indonesia) | Full regional hosting                    | Direct partner APIs (if Wanda/Parks onboard), real payments (Alipay ↔ Midtrans) | ~$300–500+     | 3–6 months     | Production-grade: live bookings, local payments, analytics dashboards for both sides |
| **Mature ops** | Redundant multi-CDN + local PoPs                            | Multi-CDN (Aliyun + Tencent + CDNetworks + Cloudflare) | Dedicated VM clusters or managed K8s in CN & ID | All partner APIs direct, aggregator fallback, analytics + reporting APIs | $500–1,000+    | 6–12 months    | Enterprise-grade SLAs, partner dashboards, API-first ecosystem for third parties |

---

## Key Insights
- Prototype is **cheap and fast** (<$70/month, 2 weeks).  
- Pilot adds **real OTA APIs** (~$150/month, 4–6 weeks).  
- Scale-up requires **jurisdictional origins** (~$300–500/month).  
- Mature ops is **enterprise-ready** ($500–1,000+, 6–12 months).  

---

## Next Steps
- Build prototype with **GitHub Pages origins + CDN-only subscriptions**.  
- Prepare **partner pitch deck** for Wanda Group and Indonesian National Parks.  
- Expand APIs from **mock → OTA aggregator → direct partner**.  

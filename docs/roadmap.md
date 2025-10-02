# Roadmap – Dragon & Garuda Network

This document outlines the staged development path for the project.  
It is a **living document** and updated as milestones shift.

---

## Stage 1 – Prototype
- Mock APIs (`/itinerary`, `/availability`, `/book`, `/order`) in `china/` and `indonesia/`.
- Static JSON responses to demonstrate flows.
- GitHub Actions to refresh mock data nightly.

## Stage 2 – Pilot
- Integrate OTA stubs (Trip.com, Fliggy for Wanda; Traveloka, Tiket.com for National Parks).
- Maintain unified API spec across both regions.
- Establish CDN/CDN-like caching for mock endpoints.

## Stage 3 – Scale
- Replace OTA stubs with direct partner APIs.
- Localize payments (Alipay/WeChat ↔ OVO/DANA/GoPay/Midtrans).
- Strengthen CDN architecture: Aliyun (China) ↔ Telkom-based/CDNetworks (Indonesia).

## Stage 4 – Mature Operations
- Extend API (`/cancel`, `/refund`, `/analytics`).
- Add partner dashboards (API-first design).
- Optimize edge delivery across both markets.

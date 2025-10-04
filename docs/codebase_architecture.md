# Codebase Architecture – Dragon & Garuda Network

This document provides a **working reference** for how the repository is structured.  
It is a development-focused guide, not part of the public-facing pitch.

---

## Repository Tree
```
Dragon_Garuda_Network/
├── README.md                 # Partner-facing overview (commercial + high-level technical)
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── architecture.md        # Technical CDN + API layer design
│   ├── cost_time_matrix.md    # Detailed cost/time breakdowns
│   ├── partner_pitch.md       # Draft templates for Wanda / National Parks
│   ├── codebase_architecture.md # Repo tree & dev notes (internal reference)
│   └── apac_expansion.md      # Future scope: APAC-wide applicability
│
├── china/                     # China-facing flow (Indonesian parks for CN users)
│   ├── mock_api/
│   │   ├── itineraries.json
│   │   ├── availability.json
│   │   └── booking_mock.json
│   └── workflows/
│       └── update_mock.yml
│
├── indonesia/                 # Indonesia-facing flow (Wanda parks for ID users)
│   ├── mock_api/
│   │   ├── itineraries.json
│   │   ├── availability.json
│   │   └── booking_mock.json
│   └── workflows/
│       └── update_mock.yml
│
└── shared/                    # Shared neutral components
└── api_spec.md                # Unified API contract: /itinerary, /availability, /book, /order
```
---

## Notes
- **README.md**: concise, partner-facing, high-level overview. Technical depth deferred to `/docs/`.  
- **docs/**: holds deeper technical materials, cost matrices, expansion notes, and pitch drafts.  
- **china/** and **indonesia/**: bilateral mock APIs and workflows.  
- **shared/**: unified API specification that underpins both regions.  

---

## Development Roadmap
1. **Prototype**
   - Use mock APIs in `china/` and `indonesia/`.
   - Sandbox payments (Midtrans/WeChat).
   - CDN delivery via Aliyun (CN) and Telkomsigma/CDNetworks (ID).

2. **Pilot**
   - Integrate OTA APIs (Trip.com, Traveloka).
   - Update mock data nightly with GitHub Actions.
   - Demonstrate live availability and test bookings.

3. **Scale-up**
   - Establish regional origins (Aliyun OSS, Jakarta DC).
   - Transition to direct partner APIs.
   - Support live localized payments.

4. **Mature ops**
   - Extend endpoints: cancel, refund, analytics.
   - Multi-CDN redundancy.
   - Partner dashboards + API-first ecosystem.

---

## Future Scope
- Expansion into wider APAC corridors (Korea, Japan, Taiwan, Singapore, Hong Kong, Australia/NZ).  
- Managed in `docs/apac_expansion.md`.  
- All expansions remain **within the Dragon & Garuda framework**, avoiding repo sprawl.

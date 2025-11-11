# Codebase Architecture – Dragon & Garuda Network

This document provides a **working reference** for how the repository is structured.  
It is a development-focused guide, not part of the public-facing pitch.

---

## Repository Tree
```
Dragon_Garuda_Network/
├── README.md                    # Partner-facing overview (commercial + high-level technical)
├── LICENSE
├── CONTRIBUTING.md              # Contribution guidelines
├── .gitignore
│
├── docs/                        # Technical documentation
│   ├── architecture.md          # Technical CDN + API layer design
│   ├── codebase_architecture.md # Repo tree & dev notes (internal reference)
│   ├── roadmap.md               # Staged development roadmap
│   ├── partner_pitch_deck.md    # Draft templates for Wanda / National Parks
│   ├── apac_expansion.md        # Future scope: APAC-wide applicability
│   └── commit_style.md          # Git conventions and best practices
│
└── shared/                      # Shared neutral components
    └── api_spec.md              # Unified API contract: /itinerary, /availability, /book, /order
```

### Planned Structure for Future Phases

As the project moves from **Prototype** to **Pilot** stage, regional implementation folders will be added:

```
Dragon_Garuda_Network/
├── china/                       # China-facing flow (Indonesian parks for CN users)
│   ├── mock_api/
│   │   ├── itineraries.json
│   │   ├── availability.json
│   │   └── booking_mock.json
│   └── workflows/
│       └── update_mock.yml
│
├── indonesia/                   # Indonesia-facing flow (Wanda parks for ID users)
│   ├── mock_api/
│   │   ├── itineraries.json
│   │   ├── availability.json
│   │   └── booking_mock.json
│   └── workflows/
│       └── update_mock.yml
│
└── examples/                    # Implementation examples
    ├── api_server/              # Sample API server implementations
    ├── cdn_config/              # CDN configuration examples
    └── integration_tests/       # Integration test examples
```
---

## Notes
- **README.md**: concise, partner-facing, high-level overview. Technical depth deferred to `/docs/`.  
- **docs/**: holds deeper technical materials, roadmaps, expansion notes, and pitch drafts.  
- **shared/**: unified API specification that underpins all regional implementations.
- **Regional folders** (china/, indonesia/, etc.): will be added in Pilot phase with mock APIs and workflows.

---

## Current Development Stage: Prototype

The repository is currently in the **Prototype** stage, focusing on:
- Establishing core documentation and specifications
- Defining API contracts and architecture patterns
- Planning CDN delivery strategies
- Engaging with potential partners (Wanda Group, Indonesian National Parks)

Regional implementation folders (china/, indonesia/) will be created during the **Pilot** phase when:
- Partner engagement confirms integration requirements
- Mock API structures are finalized based on partner feedback
- CDN delivery patterns are validated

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

# Codebase Architecture – Dragon & Garuda Network

This document provides a **working reference** for how the repository is structured.  
It is a development-focused guide, not part of the public-facing pitch.

---

## Repository Tree
```
Dragon_Garuda_Network/
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── architecture.md          # CDN + API layers (overview both sides)
│   ├── cost_time_matrix.md
│   ├── partner_pitch.md
│   └── codebase_architecture.md # Dev notes, repo tree, roadmap
│
├── china/                       # China-facing flow (for Indonesian parks)
│   ├── mock_api/
│   │   ├── itineraries.json     # National Park itineraries (CN audience)
│   │   ├── availability.json    # Mock park availability for CN users
│   │   └── booking_mock.json    # Mock booking responses (CN to ID)
│   └── workflows/
│       └── update_mock.yml      # Update itineraries/availability for China users
│
├── indonesia/                   # Indonesia-facing flow (for Wanda parks)
│   ├── mock_api/
│   │   ├── itineraries.json     # Wanda itineraries (ID audience)
│   │   ├── availability.json    # Mock Wanda availability for ID users
│   │   └── booking_mock.json    # Mock booking responses (ID to CN)
│   └── workflows/
│       └── update_mock.yml      # Update itineraries/availability for Indonesia users
│
└── shared/                      # Shared neutral components
    └── api_spec.md              # Unified API contract: /itinerary, /availability, /book, /order
```
---

## Notes
- **README.md**: concise, partner-facing, includes cost/time matrix.  
- **docs/**: background material, technical architecture, partner communication drafts.  
- **mock_api/**: simulated APIs for prototype and demo purposes.  
- **.github/workflows/**: automation for refreshing mock data and updating docs.  

---

## Next Development Steps
1. Define minimal API spec (`/itinerary`, `/availability`, `/book`, `/order`) in `mock_api/`.  
2. Extend GitHub Actions to fetch OTA API stubs (Trip.com, Traveloka).  
3. Transition `mock_api/` into a real lightweight backend (FastAPI/Flask).  

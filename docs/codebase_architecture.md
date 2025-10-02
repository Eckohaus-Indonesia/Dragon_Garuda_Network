# Codebase Architecture – Dragon & Garuda Network

This document provides a **working reference** for how the repository is structured.  
It is a development-focused guide, not part of the public-facing pitch.

---

## Repository Tree
```
Dragon_Garuda_Network/
├── README.md               # High-level project overview (partners, pitch-friendly)
├── docs/
│   ├── architecture.md     # CDN + API layers (China ↔ Indonesia)
│   ├── cost_time_matrix.md
│   ├── partner_pitch.md
│   └── codebase_architecture.md  # Repo tree & dev notes (internal reference)
├── mock_api/
│   ├── itineraries.json
│   ├── availability.json
│   └── booking_mock.json
└── .github/workflows/
    └── update_mock.yml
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

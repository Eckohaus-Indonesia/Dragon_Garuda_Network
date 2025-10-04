# Contributing – Dragon & Garuda Network 

This repository is built as a **framework** for cross-border API + CDN integration.  
The goal is to keep the structure clear so that contributors in different regions can plug in their local expertise.

---

## How to Contribute

1. **Regional Flows**
   - Each country corridor has its own folder (`china/`, `indonesia/`, `korea/`, `japan/`, etc.).
   - Add or update **mock APIs** (`itineraries.json`, `availability.json`, `booking_mock.json`) to reflect local ticketing or itinerary flows.
   - Keep the schema consistent with [`shared/api_spec.md`](shared/api_spec.md).

2. **Documentation**
   - Expand technical notes in `/docs/` (e.g. CDN profiles, payment providers, OTA APIs).
   - Add local context to `apac_expansion.md` if you are mapping a new region.

3. **Workflows**
   - If setting up auto-updates, add them in the `workflows/` folder under the relevant region.
   - Keep automation lightweight (mock data updates, OTA stubs, etc.).

---

## Collaboration Principles
- **Keep it modular** → every new contribution should fit inside a region folder or shared spec.  
- **Stay lightweight** → mock APIs and docs first, before live integrations.  
- **Document locally** → explain in comments or markdown how a local API/CDN works, even if no live access yet.  
- **Bridge focus** → all contributions should support the two-way consumer bridge model (A ⇄ B flows).

---

## Getting Started
- Review the current [API Specification](shared/api_spec.md).  
- Check `china/` and `indonesia/` folders for working examples.  
- For new regions, create a folder (e.g. `korea/`) with a `mock_api/` subfolder and follow the same structure.  

---

By keeping the structure consistent, we can extend this framework across APAC without fragmenting into separate repos.

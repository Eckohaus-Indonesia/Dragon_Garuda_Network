# Contributing – Dragon & Garuda Network 

This repository is built as a **framework** for cross-border API + CDN integration.  
The goal is to keep the structure clear so that contributors in different regions can plug in their local expertise.

---

## How to Contribute

1. **Regional Flows** (Pilot Phase and Beyond)
   - Each country corridor will have its own folder (`china/`, `indonesia/`, `korea/`, `japan/`, etc.).
   - Contributors will add **mock APIs** (`itineraries.json`, `availability.json`, `booking_mock.json`) to reflect local ticketing or itinerary flows.
   - All implementations must remain consistent with [`shared/api_spec.md`](shared/api_spec.md).
   - **Current Status**: Regional folders will be created during Pilot phase based on partner requirements.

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

### Current Stage: Prototype
The repository is currently in the **Prototype** stage. To contribute:

1. **Review Core Documentation**
   - Read the [API Specification](shared/api_spec.md) to understand the unified API contract
   - Review [Architecture Guide](docs/architecture.md) for system design
   - Check the [Roadmap](docs/roadmap.md) for current priorities

2. **Documentation Contributions**
   - Expand technical notes in `/docs/` (e.g., CDN profiles, payment providers, OTA APIs)
   - Add local context to `apac_expansion.md` if you are mapping a new region
   - Improve clarity and organization of existing documentation

3. **Future Regional Implementations**
   - Regional folders (`china/`, `indonesia/`, etc.) will be created during Pilot phase
   - When ready, create a folder (e.g., `korea/`) with a `mock_api/` subfolder
   - Follow the structure planned in `docs/codebase_architecture.md`

---

## What Can You Contribute Now?

During the Prototype stage, valuable contributions include:
- **Documentation improvements**: Clarity, examples, cross-references
- **API specification enhancements**: Additional endpoints, error handling patterns
- **Regional research**: CDN providers, payment systems, OTA integrations for new markets
- **Architecture recommendations**: Security, scalability, monitoring strategies
- **Example implementations**: Sample code showing how to consume the API

---

By keeping the structure consistent, we can extend this framework across APAC without fragmenting into separate repos.

# API Specification – Dragon & Garuda Network

This file defines the **unified API contract** used across the project.  
Both `china/` (Indonesian parks → Chinese consumers) and `indonesia/` (Wanda parks → Indonesian consumers) follow this schema.

---

## Base Endpoints

- `/itinerary` → Returns available itineraries (park entry, theme park tickets, transport bundles).  
- `/availability` → Returns availability for a given itinerary and date.  
- `/book` → Creates a booking request.  
- `/order` → Returns order status and payment confirmation.

---

## Endpoint Details

### 1. `GET /itinerary`

**Description:**  
List itineraries for parks, theme parks, or bundled travel options.  

**Example Response:**
```json
[
  {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "location": "Shanghai, China",
    "price": {
      "currency": "CNY",
      "amount": 320
    },
    "validity": "2025-01-01 to 2025-12-31"
  },
  {
    "id": "IDNP-101",
    "title": "Komodo National Park (Entry + Boat)",
    "location": "Labuan Bajo, Indonesia",
    "price": {
      "currency": "IDR",
      "amount": 500000
    },
    "validity": "2025-02-01 to 2025-11-30"
  }
]

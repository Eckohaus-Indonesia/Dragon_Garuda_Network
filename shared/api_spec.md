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

**Description**  
List itineraries for parks, theme parks, or bundled travel options.  

**Example Response**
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
```

---

### 2. `GET /availability`

**Description**  
Checks availability of a specific itinerary on a given date.  

**Parameters**  
- `id` (string) – itinerary ID  
- `date` (ISO 8601 string) – desired date  

**Example Response**
```json
{
  "id": "IDNP-101",
  "date": "2025-05-10",
  "available": true,
  "remaining": 42,
  "currency": "IDR",
  "price": 500000
}
```

---

### 3. `POST /book`

**Description**  
Creates a booking.  

**Request Body**
```json
{
  "id": "WNDA-001",
  "date": "2025-06-15",
  "name": "Alice Tan",
  "tickets": 2,
  "payment_method": "WeChatPay"
}
```

**Example Response**
```json
{
  "booking_id": "BK-789123",
  "status": "pending_payment",
  "amount": 640,
  "currency": "CNY",
  "payment_url": "https://pay.wechat.com/tx/789123"
}
```

---

### 4. `GET /order`

**Description**  
Fetches the status of an existing booking.  

**Parameters**  
- `booking_id` (string)  

**Example Response**
```json
{
  "booking_id": "BK-789123",
  "status": "confirmed",
  "amount": 640,
  "currency": "CNY",
  "payment_status": "paid",
  "issued_at": "2025-06-01T12:00:00Z"
}
```

---

## Design Notes

- **Currencies**  
  - China-facing flow → use **CNY (¥)**  
  - Indonesia-facing flow → use **IDR (Rp)**  

- **Payments**  
  - `/book` integrates with local providers:  
    - China → Alipay, WeChat Pay  
    - Indonesia → OVO, DANA, GoPay, Midtrans  

- **Extensibility**  
  Future endpoints may include:  
  - `/cancel` – cancel a booking  
  - `/refund` – request a refund  
  - `/analytics` – fetch booking and demand statistics  

---

## Implementation Roadmap

1. **Prototype**  
   - Mock JSON responses in `china/mock_api/` and `indonesia/mock_api/`.  
   - Simulate bookings with static payment URLs.  

2. **Pilot**  
   - Integrate OTA APIs (Trip.com, Fliggy for Wanda; Traveloka, Tiket.com for National Parks).  
   - Update JSON nightly via GitHub Actions.  

3. **Scale-up**  
   - Replace OTA stubs with direct partner APIs.  
   - Localize payments (Alipay ↔ Midtrans).  

4. **Mature ops**  
   - Extend to `/cancel`, `/refund`, `/analytics`.  
   - Provide partner dashboards with API-first access.  

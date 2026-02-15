# API Specification – Dragon & Garuda Network

This file defines the **unified API contract** used across the project.  
Both `china/` (Indonesian parks → Chinese consumers) and `indonesia/` (Wanda parks → Indonesian consumers) follow this schema.

**Version:** 1.0  
**Base URL:** `https://api.dragongaruda.network/v1`  
**Documentation:** This specification  
**Related:** [Error Handling Guide](../docs/error_handling.md), [Security Guidelines](../docs/security.md)

---

## Table of Contents
- [Authentication](#authentication)
- [Base Endpoints](#base-endpoints)
- [Endpoint Details](#endpoint-details)
  - [GET /itinerary](#1-get-itinerary)
  - [GET /availability](#2-get-availability)
  - [POST /book](#3-post-book)
  - [GET /order](#4-get-order)
- [Design Notes](#design-notes)
- [Rate Limiting](#rate-limiting)
- [Versioning](#versioning)
- [Implementation Roadmap](#implementation-roadmap)

---

## Authentication

### Prototype Stage
- **No authentication required** for mock APIs
- Designed for demonstration and partner evaluation

### Pilot & Production Stages
- **API Key authentication** via header:
  ```
  X-API-Key: your_api_key_here
  ```
- **OAuth 2.0** for user-specific operations (future)
- **Rate limiting** based on API key

**See also:** [Security Guidelines](../docs/security.md)

---

## Base Endpoints

All endpoints are versioned and prefixed with `/v1`:

- **`GET /v1/itinerary`** → Returns available itineraries (park entry, theme park tickets, transport bundles)
- **`GET /v1/availability`** → Returns availability for a given itinerary and date
- **`POST /v1/book`** → Creates a booking request
- **`GET /v1/order`** → Returns order status and payment confirmation

**Base URL:** `https://api.dragongaruda.network/v1`

---

## Common Headers

### Request Headers
```
Content-Type: application/json
Accept: application/json
X-API-Key: your_api_key_here (Production only)
Accept-Language: en-US, zh-CN, id-ID (Optional, for localized responses)
```

### Response Headers
```
Content-Type: application/json
X-Request-ID: unique_request_identifier
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 995
X-RateLimit-Reset: 1735736445
Cache-Control: public, max-age=300 (for cacheable endpoints)
```

---

## Endpoint Details

### 1. `GET /itinerary`

**Description**  
List itineraries for parks, theme parks, or bundled travel options.

**Endpoint:** `/v1/itinerary`

**Method:** `GET`

**Query Parameters (Optional)**
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `location` | string | Filter by location | `Shanghai`, `Bali` |
| `category` | string | Filter by category | `theme_park`, `national_park` |
| `min_price` | number | Minimum price filter | `100` |
| `max_price` | number | Maximum price filter | `1000` |
| `currency` | string | Currency code | `CNY`, `IDR`, `USD` |

**Success Response (200 OK)**
```json
[
  {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "description": "Full day access to Wanda Theme Park in Shanghai with all attractions",
    "location": "Shanghai, China",
    "category": "theme_park",
    "price": {
      "currency": "CNY",
      "amount": 320,
      "formatted": "¥320"
    },
    "validity": "2025-01-01 to 2025-12-31",
    "capacity": "unlimited",
    "images": [
      "https://cdn.example.com/wanda-shanghai-1.jpg",
      "https://cdn.example.com/wanda-shanghai-2.jpg"
    ],
    "highlights": [
      "Access to all attractions",
      "Free parking",
      "Discounted food voucher included"
    ]
  },
  {
    "id": "IDNP-101",
    "title": "Komodo National Park (Entry + Boat)",
    "description": "National park entry with boat tour to see Komodo dragons",
    "location": "Labuan Bajo, Indonesia",
    "category": "national_park",
    "price": {
      "currency": "IDR",
      "amount": 500000,
      "formatted": "Rp 500,000"
    },
    "validity": "2025-02-01 to 2025-11-30",
    "capacity": "limited",
    "images": [
      "https://cdn.example.com/komodo-1.jpg",
      "https://cdn.example.com/komodo-2.jpg"
    ],
    "highlights": [
      "Guided boat tour",
      "Komodo dragon viewing",
      "Snorkeling equipment included"
    ]
  }
]
```

**Error Responses**
- `500 Internal Server Error` – See [Error Handling Guide](../docs/error_handling.md)

**Caching:** This endpoint can be cached for 5 minutes (CDN layer)

**Example Request**
```bash
curl -X GET "https://api.dragongaruda.network/v1/itinerary?location=Shanghai&currency=CNY" \
  -H "Accept: application/json" \
  -H "X-API-Key: your_api_key"
```

---

### 2. `GET /availability`

**Description**  
Checks availability of a specific itinerary on a given date.

**Endpoint:** `/v1/availability`

**Method:** `GET`

**Query Parameters (Required)**
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `id` | string | Itinerary ID | `IDNP-101` |
| `date` | string | Desired date (ISO 8601) | `2025-05-10` |

**Query Parameters (Optional)**
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `tickets` | number | Number of tickets to check | `2` |

**Success Response (200 OK)**
```json
{
  "id": "IDNP-101",
  "date": "2025-05-10",
  "available": true,
  "remaining": 42,
  "currency": "IDR",
  "price": 500000,
  "formatted_price": "Rp 500,000",
  "booking_deadline": "2025-05-09T18:00:00Z",
  "cancellation_policy": "Free cancellation up to 24 hours before visit"
}
```

**Error Responses**
- `400 Bad Request` – Missing or invalid parameters (see [Error Handling](../docs/error_handling.md))
- `404 Not Found` – Itinerary not found
- `500 Internal Server Error` – Unexpected error

**Caching:** This endpoint should NOT be cached (real-time availability)

**Example Request**
```bash
curl -X GET "https://api.dragongaruda.network/v1/availability?id=IDNP-101&date=2025-05-10" \
  -H "Accept: application/json" \
  -H "X-API-Key: your_api_key"
```

**Example: No Availability (200 OK - not an error)**
```json
{
  "id": "IDNP-101",
  "date": "2025-05-10",
  "available": false,
  "remaining": 0,
  "currency": "IDR",
  "price": 500000,
  "formatted_price": "Rp 500,000",
  "message": "Fully booked for this date",
  "alternative_dates": [
    "2025-05-11",
    "2025-05-12",
    "2025-05-13"
  ]
}
```

---

### 3. `POST /book`

**Description**  
Creates a booking.

**Endpoint:** `/v1/book`

**Method:** `POST`

**Content-Type:** `application/json`

**Request Body**
```json
{
  "id": "WNDA-001",
  "date": "2025-06-15",
  "name": "Alice Tan",
  "email": "alice.tan@example.com",
  "phone": "+86-138-0000-0000",
  "tickets": 2,
  "payment_method": "WeChatPay",
  "special_requests": "Wheelchair accessible seating preferred"
}
```

**Request Fields**
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Itinerary ID |
| `date` | string | Yes | Visit date (ISO 8601) |
| `name` | string | Yes | Customer name |
| `email` | string | Yes | Customer email |
| `phone` | string | No | Contact phone number |
| `tickets` | number | Yes | Number of tickets (min: 1, max: 10) |
| `payment_method` | string | Yes | Payment method (see supported methods below) |
| `special_requests` | string | No | Special requirements or notes |

**Supported Payment Methods**
- **China flow:** `WeChatPay`, `Alipay`
- **Indonesia flow:** `OVO`, `DANA`, `GoPay`, `Midtrans`

**Success Response (201 Created)**
```json
{
  "booking_id": "BK-789123",
  "status": "pending_payment",
  "amount": 640,
  "currency": "CNY",
  "formatted_amount": "¥640",
  "payment_url": "https://pay.wechat.com/tx/789123",
  "qr_code_url": "https://api.dragongaruda.network/v1/payment/qr/789123",
  "expires_at": "2025-06-01T12:30:00Z",
  "created_at": "2025-06-01T12:00:00Z",
  "itinerary": {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "date": "2025-06-15"
  }
}
```

**Response Fields**
| Field | Type | Description |
|-------|------|-------------|
| `booking_id` | string | Unique booking identifier |
| `status` | string | Booking status: `pending_payment`, `confirmed`, `cancelled` |
| `amount` | number | Total amount to pay |
| `currency` | string | Currency code |
| `payment_url` | string | URL to complete payment |
| `qr_code_url` | string | URL to payment QR code (optional) |
| `expires_at` | string | Payment expiration time (ISO 8601) |

**Error Responses**
- `400 Bad Request` – Validation errors (see [Error Handling](../docs/error_handling.md))
- `409 Conflict` – Insufficient capacity or duplicate booking
- `502 Bad Gateway` – Payment provider unavailable

**Example Request**
```bash
curl -X POST "https://api.dragongaruda.network/v1/book" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your_api_key" \
  -d '{
    "id": "WNDA-001",
    "date": "2025-06-15",
    "name": "Alice Tan",
    "email": "alice.tan@example.com",
    "tickets": 2,
    "payment_method": "WeChatPay"
  }'
```

---

### 4. `GET /order`

**Description**  
Fetches the status of an existing booking.

**Endpoint:** `/v1/order`

**Method:** `GET`

**Query Parameters (Required)**
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `booking_id` | string | Booking identifier | `BK-789123` |

**Success Response (200 OK)**
```json
{
  "booking_id": "BK-789123",
  "status": "confirmed",
  "amount": 640,
  "currency": "CNY",
  "formatted_amount": "¥640",
  "payment_status": "paid",
  "payment_method": "WeChatPay",
  "payment_date": "2025-06-01T12:05:00Z",
  "created_at": "2025-06-01T12:00:00Z",
  "confirmed_at": "2025-06-01T12:05:30Z",
  "customer": {
    "name": "Alice Tan",
    "email": "alice.tan@example.com",
    "phone": "+86-138-0000-0000"
  },
  "itinerary": {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "date": "2025-06-15",
    "location": "Shanghai, China"
  },
  "tickets": 2,
  "qr_code_url": "https://cdn.example.com/tickets/BK-789123.png",
  "ticket_urls": [
    "https://cdn.example.com/tickets/BK-789123-1.pdf",
    "https://cdn.example.com/tickets/BK-789123-2.pdf"
  ],
  "cancellation_policy": "Free cancellation up to 24 hours before visit",
  "can_cancel": true
}
```

**Booking Status Values**
- `pending_payment` – Awaiting payment completion
- `confirmed` – Payment received, booking confirmed
- `cancelled` – Booking cancelled by user or system
- `expired` – Payment deadline passed without payment
- `refunded` – Booking cancelled and refunded

**Error Responses**
- `404 Not Found` – Booking not found
- `403 Forbidden` – Unauthorized access to booking

**Example Request**
```bash
curl -X GET "https://api.dragongaruda.network/v1/order?booking_id=BK-789123" \
  -H "Accept: application/json" \
  -H "X-API-Key: your_api_key"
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

## Rate Limiting

To ensure fair usage and system stability, API requests are rate-limited.

### Rate Limits
- **Prototype:** No rate limiting
- **Pilot/Production:**
  - Unauthenticated: 100 requests/minute per IP
  - Authenticated: 1,000 requests/minute per API key
  - Burst allowance: 20% above limit for short periods

### Rate Limit Headers
Every response includes rate limit information:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 995
X-RateLimit-Reset: 1735736445
```

### Rate Limit Exceeded Response (429)
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "details": "Rate limit: 1000 requests per minute. Please retry after 45 seconds.",
    "retry_after": 45
  }
}
```

**See also:** [Error Handling Guide](../docs/error_handling.md#5-rate-limiting-response)

---

## Versioning

### API Version Strategy
- All endpoints include version in the path: `/v1/itinerary`
- Version changes for breaking changes only
- Non-breaking changes added to current version
- Deprecated versions supported for minimum 6 months

### Version Lifecycle
1. **Current version** (v1): Fully supported
2. **Deprecated version**: Supported but not recommended
3. **Sunset version**: No longer supported

### Deprecation Process
1. New version released (e.g., v2)
2. Deprecation notice added to response headers
3. 6-month grace period
4. Old version sunset (returns 410 Gone)

**Deprecation Header Example:**
```
Deprecation: true
Sunset: Sat, 31 Dec 2025 23:59:59 GMT
Link: <https://docs.dragongaruda.network/migration/v1-to-v2>; rel="deprecation"
```  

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

# Error Handling & API Response Standards – Dragon & Garuda Network

This document defines standard error handling patterns and response formats for all API endpoints in the Dragon & Garuda Network.

---

## 1. HTTP Status Codes

### Success Responses
- **200 OK** – Request succeeded (GET, PUT, PATCH)
- **201 Created** – Resource created successfully (POST)
- **202 Accepted** – Request accepted for processing (async operations)
- **204 No Content** – Request succeeded with no response body (DELETE)

### Client Error Responses
- **400 Bad Request** – Invalid request format or parameters
- **401 Unauthorized** – Missing or invalid authentication
- **403 Forbidden** – Valid auth but insufficient permissions
- **404 Not Found** – Resource does not exist
- **409 Conflict** – Request conflicts with current state (e.g., double booking)
- **422 Unprocessable Entity** – Valid format but semantic errors
- **429 Too Many Requests** – Rate limit exceeded

### Server Error Responses
- **500 Internal Server Error** – Unexpected server error
- **502 Bad Gateway** – Upstream service failure (e.g., OTA API down)
- **503 Service Unavailable** – Temporary service unavailability
- **504 Gateway Timeout** – Upstream service timeout

---

## 2. Standard Error Response Format

All error responses follow a consistent JSON structure:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error description",
    "details": "Additional context or guidance (optional)",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_abc123xyz",
    "field_errors": [
      {
        "field": "date",
        "message": "Date must be in ISO 8601 format"
      }
    ]
  }
}
```

### Field Descriptions
- **code** – Machine-readable error identifier (uppercase snake_case)
- **message** – Human-readable error description
- **details** – Additional context, troubleshooting hints, or links to documentation
- **timestamp** – ISO 8601 timestamp when error occurred
- **request_id** – Unique identifier for request tracing (helps with debugging)
- **field_errors** – Array of field-specific validation errors (optional)

---

## 3. Standard Error Codes

### Authentication & Authorization Errors
- **INVALID_API_KEY** – API key is missing or invalid
- **EXPIRED_TOKEN** – Authentication token has expired
- **INSUFFICIENT_PERMISSIONS** – User lacks required permissions
- **ACCOUNT_SUSPENDED** – Account has been suspended

### Validation Errors
- **MISSING_REQUIRED_FIELD** – Required field is missing
- **INVALID_FIELD_FORMAT** – Field format is incorrect
- **INVALID_DATE_RANGE** – Date range is invalid
- **INVALID_CURRENCY** – Currency code is not supported
- **INVALID_PAYMENT_METHOD** – Payment method is not supported

### Business Logic Errors
- **ITINERARY_NOT_FOUND** – Requested itinerary does not exist
- **NO_AVAILABILITY** – No availability for requested date
- **BOOKING_ALREADY_EXISTS** – Duplicate booking detected
- **INSUFFICIENT_CAPACITY** – Not enough capacity for requested tickets
- **BOOKING_NOT_FOUND** – Booking ID does not exist
- **PAYMENT_FAILED** – Payment processing failed
- **REFUND_NOT_ALLOWED** – Booking cannot be refunded (policy violation)

### System Errors
- **INTERNAL_ERROR** – Unexpected internal error
- **SERVICE_UNAVAILABLE** – Service temporarily unavailable
- **UPSTREAM_TIMEOUT** – Partner/OTA API timeout
- **RATE_LIMIT_EXCEEDED** – Too many requests from this client

---

## 4. Endpoint-Specific Error Examples

### GET /itinerary

**Example: Success**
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
  }
]
```

**Example: Internal Error (500)**
```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred while fetching itineraries",
    "details": "Please try again later. If the problem persists, contact support.",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_abc123xyz"
  }
}
```

---

### GET /availability

**Example: Success**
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

**Example: Missing Parameter (400)**
```json
{
  "error": {
    "code": "MISSING_REQUIRED_FIELD",
    "message": "Required parameter is missing",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_def456uvw",
    "field_errors": [
      {
        "field": "id",
        "message": "Itinerary ID is required"
      }
    ]
  }
}
```

**Example: Invalid Date Format (400)**
```json
{
  "error": {
    "code": "INVALID_FIELD_FORMAT",
    "message": "Invalid field format",
    "details": "Date must be in ISO 8601 format (YYYY-MM-DD)",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_ghi789rst",
    "field_errors": [
      {
        "field": "date",
        "message": "Expected ISO 8601 format (YYYY-MM-DD), received '05/10/2025'"
      }
    ]
  }
}
```

**Example: Itinerary Not Found (404)**
```json
{
  "error": {
    "code": "ITINERARY_NOT_FOUND",
    "message": "Itinerary not found",
    "details": "No itinerary exists with ID 'INVALID-999'",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_jkl012mno"
  }
}
```

**Example: No Availability (200 - not an error)**
```json
{
  "id": "IDNP-101",
  "date": "2025-05-10",
  "available": false,
  "remaining": 0,
  "currency": "IDR",
  "price": 500000,
  "message": "Fully booked for this date"
}
```

---

### POST /book

**Example: Success (201)**
```json
{
  "booking_id": "BK-789123",
  "status": "pending_payment",
  "amount": 640,
  "currency": "CNY",
  "payment_url": "https://pay.wechat.com/tx/789123",
  "expires_at": "2025-06-01T12:30:00Z"
}
```

**Example: Validation Errors (400)**
```json
{
  "error": {
    "code": "INVALID_FIELD_FORMAT",
    "message": "Request contains validation errors",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_pqr345stu",
    "field_errors": [
      {
        "field": "tickets",
        "message": "Tickets must be a positive integer, received '0'"
      },
      {
        "field": "payment_method",
        "message": "Unsupported payment method 'Bitcoin'. Supported methods: WeChatPay, Alipay"
      }
    ]
  }
}
```

**Example: No Availability (409)**
```json
{
  "error": {
    "code": "INSUFFICIENT_CAPACITY",
    "message": "Not enough capacity available",
    "details": "Requested 5 tickets but only 2 remaining for this date",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_vwx678yza"
  }
}
```

**Example: Duplicate Booking (409)**
```json
{
  "error": {
    "code": "BOOKING_ALREADY_EXISTS",
    "message": "A booking already exists for this itinerary and date",
    "details": "Existing booking ID: BK-789100. Please check your order status or create a new booking for a different date.",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_bcd901efg"
  }
}
```

**Example: Payment Processing Error (502)**
```json
{
  "error": {
    "code": "PAYMENT_FAILED",
    "message": "Payment processing failed",
    "details": "Payment provider (WeChat Pay) returned an error. Please try again or use a different payment method.",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_hij234klm"
  }
}
```

---

### GET /order

**Example: Success (200)**
```json
{
  "booking_id": "BK-789123",
  "status": "confirmed",
  "amount": 640,
  "currency": "CNY",
  "payment_status": "paid",
  "issued_at": "2025-06-01T12:00:00Z",
  "itinerary": {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "date": "2025-06-15"
  },
  "tickets": 2,
  "qr_code_url": "https://cdn.example.com/tickets/BK-789123.png"
}
```

**Example: Booking Not Found (404)**
```json
{
  "error": {
    "code": "BOOKING_NOT_FOUND",
    "message": "Booking not found",
    "details": "No booking exists with ID 'BK-INVALID'",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_nop567qrs"
  }
}
```

**Example: Unauthorized Access (403)**
```json
{
  "error": {
    "code": "INSUFFICIENT_PERMISSIONS",
    "message": "You do not have permission to view this booking",
    "details": "This booking belongs to a different user",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_tuv890wxy"
  }
}
```

---

## 5. Rate Limiting Response

When rate limit is exceeded, return **429 Too Many Requests** with retry information:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "details": "Rate limit: 100 requests per minute. Please retry after 45 seconds.",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_zab123cde",
    "retry_after": 45
  }
}
```

**Response Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1735736445
Retry-After: 45
```

---

## 6. Pagination (Future Enhancement)

For endpoints that return lists, pagination will follow this pattern:

**Request:**
```
GET /itinerary?page=2&per_page=20
```

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "current_page": 2,
    "per_page": 20,
    "total_pages": 5,
    "total_items": 87,
    "has_next": true,
    "has_previous": true,
    "next_page": "/itinerary?page=3&per_page=20",
    "previous_page": "/itinerary?page=1&per_page=20"
  }
}
```

---

## 7. API Versioning

All endpoints include version in the path:

```
https://api.dragongaruda.network/v1/itinerary
https://api.dragongaruda.network/v1/availability
```

**Version deprecation error (410 Gone):**
```json
{
  "error": {
    "code": "API_VERSION_DEPRECATED",
    "message": "API version no longer supported",
    "details": "API v1 is deprecated as of 2025-01-01. Please upgrade to v2. See documentation: https://docs.dragongaruda.network/migration/v1-to-v2",
    "timestamp": "2025-06-01T12:00:00Z",
    "request_id": "req_fgh456ijk"
  }
}
```

---

## 8. Best Practices for Error Handling

### For API Consumers
1. **Always check HTTP status code** before parsing response
2. **Use request_id** when contacting support for debugging
3. **Handle field_errors** for form validation feedback
4. **Implement exponential backoff** for 5xx errors
5. **Respect Retry-After** header for rate limiting
6. **Display user-friendly messages** based on error codes

### For API Developers
1. **Never expose internal details** in error messages (no stack traces, SQL queries)
2. **Log full error context** server-side with request_id for debugging
3. **Use specific error codes** rather than generic messages
4. **Include actionable guidance** in the details field
5. **Maintain consistent error format** across all endpoints
6. **Document all error codes** in API specification

---

## 9. Monitoring & Alerting

### Error Rate Monitoring
- Track error rates by endpoint and error code
- Alert on sudden spikes in 4xx or 5xx errors
- Monitor upstream service failures (502, 504)

### Key Metrics
- **4xx Error Rate**: Indicates client integration issues or attacks
- **5xx Error Rate**: Indicates system health problems
- **Average Response Time**: Correlate with error rates
- **Error Code Distribution**: Identify common failure patterns

---

## 10. Future Enhancements

### Planned Additions
- **Localized error messages** – Support for Chinese, Indonesian, and English
- **Error recovery suggestions** – Automated suggestions for common errors
- **Developer-friendly errors** – Enhanced debugging information in development environment
- **Webhook error notifications** – Real-time error notifications for partners

---

## Related Documentation
- [API Specification](../shared/api_spec.md) – Full API contract
- [Security Guidelines](security.md) – Authentication and security patterns
- [Architecture Guide](architecture.md) – System architecture

For questions about error handling, see the API documentation or contact the development team.

# API Implementation Examples – Dragon & Garuda Network

This guide provides practical examples of how to implement and consume the Dragon & Garuda Network API.

---

## Table of Contents
- [Quick Start](#quick-start)
- [Example Implementations](#example-implementations)
- [Client Examples](#client-examples)
- [Mock API Setup](#mock-api-setup)
- [Testing Examples](#testing-examples)

---

## Quick Start

### Prerequisites
- Node.js 18+ (for JavaScript examples)
- Python 3.8+ (for Python examples)
- cURL (for command-line testing)

### Base URL
```
Prototype: https://pages.github.com/dragon-garuda-network/ (future)
Production: https://api.dragongaruda.network/v1
```

---

## Example Implementations

### 1. Simple API Server (Node.js/Express)

**File: `server.js`**
```javascript
const express = require('express');
const cors = require('cors');
const app = express();

// Middleware
app.use(cors());
app.use(express.json());

// Mock data
const itineraries = [
  {
    id: 'WNDA-001',
    title: 'Wanda Park – Shanghai (Day Ticket)',
    description: 'Full day access to Wanda Theme Park in Shanghai',
    location: 'Shanghai, China',
    category: 'theme_park',
    price: { currency: 'CNY', amount: 320, formatted: '¥320' },
    validity: '2025-01-01 to 2025-12-31',
    capacity: 'unlimited',
    images: ['https://example.com/wanda-1.jpg'],
    highlights: ['All attractions', 'Free parking', 'Food voucher']
  },
  {
    id: 'IDNP-101',
    title: 'Komodo National Park (Entry + Boat)',
    description: 'National park entry with boat tour',
    location: 'Labuan Bajo, Indonesia',
    category: 'national_park',
    price: { currency: 'IDR', amount: 500000, formatted: 'Rp 500,000' },
    validity: '2025-02-01 to 2025-11-30',
    capacity: 'limited',
    images: ['https://example.com/komodo-1.jpg'],
    highlights: ['Guided boat tour', 'Komodo viewing', 'Snorkeling']
  }
];

// GET /v1/itinerary
app.get('/v1/itinerary', (req, res) => {
  const { location, category, min_price, max_price, currency } = req.query;
  
  let filtered = [...itineraries];
  
  if (location) {
    filtered = filtered.filter(i => 
      i.location.toLowerCase().includes(location.toLowerCase())
    );
  }
  
  if (category) {
    filtered = filtered.filter(i => i.category === category);
  }
  
  if (currency) {
    filtered = filtered.filter(i => i.price.currency === currency);
  }
  
  if (min_price) {
    filtered = filtered.filter(i => i.price.amount >= parseFloat(min_price));
  }
  
  if (max_price) {
    filtered = filtered.filter(i => i.price.amount <= parseFloat(max_price));
  }
  
  res.json(filtered);
});

// GET /v1/availability
app.get('/v1/availability', (req, res) => {
  const { id, date, tickets = 1 } = req.query;
  
  if (!id || !date) {
    return res.status(400).json({
      error: {
        code: 'MISSING_REQUIRED_FIELD',
        message: 'Missing required parameters: id and date',
        timestamp: new Date().toISOString(),
        request_id: generateRequestId()
      }
    });
  }
  
  const itinerary = itineraries.find(i => i.id === id);
  
  if (!itinerary) {
    return res.status(404).json({
      error: {
        code: 'ITINERARY_NOT_FOUND',
        message: 'Itinerary not found',
        details: `No itinerary exists with ID '${id}'`,
        timestamp: new Date().toISOString(),
        request_id: generateRequestId()
      }
    });
  }
  
  // Simulate availability check
  const available = Math.random() > 0.3; // 70% chance of availability
  const remaining = available ? Math.floor(Math.random() * 50) + 1 : 0;
  
  res.json({
    id: itinerary.id,
    date,
    available,
    remaining,
    currency: itinerary.price.currency,
    price: itinerary.price.amount,
    formatted_price: itinerary.price.formatted,
    booking_deadline: new Date(new Date(date).getTime() - 86400000).toISOString(),
    cancellation_policy: 'Free cancellation up to 24 hours before visit'
  });
});

// POST /v1/book
app.post('/v1/book', (req, res) => {
  const { id, date, name, email, tickets, payment_method } = req.body;
  
  // Validation
  const errors = [];
  if (!id) errors.push({ field: 'id', message: 'Itinerary ID is required' });
  if (!date) errors.push({ field: 'date', message: 'Date is required' });
  if (!name) errors.push({ field: 'name', message: 'Name is required' });
  if (!email) errors.push({ field: 'email', message: 'Email is required' });
  if (!tickets || tickets < 1) errors.push({ field: 'tickets', message: 'Tickets must be at least 1' });
  if (!payment_method) errors.push({ field: 'payment_method', message: 'Payment method is required' });
  
  if (errors.length > 0) {
    return res.status(400).json({
      error: {
        code: 'INVALID_FIELD_FORMAT',
        message: 'Request contains validation errors',
        timestamp: new Date().toISOString(),
        request_id: generateRequestId(),
        field_errors: errors
      }
    });
  }
  
  const itinerary = itineraries.find(i => i.id === id);
  
  if (!itinerary) {
    return res.status(404).json({
      error: {
        code: 'ITINERARY_NOT_FOUND',
        message: 'Itinerary not found',
        timestamp: new Date().toISOString(),
        request_id: generateRequestId()
      }
    });
  }
  
  const booking_id = `BK-${Date.now()}`;
  const amount = itinerary.price.amount * tickets;
  
  res.status(201).json({
    booking_id,
    status: 'pending_payment',
    amount,
    currency: itinerary.price.currency,
    formatted_amount: `${itinerary.price.currency} ${amount}`,
    payment_url: `https://pay.example.com/${booking_id}`,
    qr_code_url: `https://api.dragongaruda.network/v1/payment/qr/${booking_id}`,
    expires_at: new Date(Date.now() + 1800000).toISOString(),
    created_at: new Date().toISOString(),
    itinerary: {
      id: itinerary.id,
      title: itinerary.title,
      date
    }
  });
});

// GET /v1/order
app.get('/v1/order', (req, res) => {
  const { booking_id } = req.query;
  
  if (!booking_id) {
    return res.status(400).json({
      error: {
        code: 'MISSING_REQUIRED_FIELD',
        message: 'Booking ID is required',
        timestamp: new Date().toISOString(),
        request_id: generateRequestId()
      }
    });
  }
  
  // Mock order response
  res.json({
    booking_id,
    status: 'confirmed',
    amount: 640,
    currency: 'CNY',
    formatted_amount: '¥640',
    payment_status: 'paid',
    payment_method: 'WeChatPay',
    payment_date: new Date(Date.now() - 300000).toISOString(),
    created_at: new Date(Date.now() - 600000).toISOString(),
    confirmed_at: new Date(Date.now() - 300000).toISOString(),
    customer: {
      name: 'Alice Tan',
      email: 'alice.tan@example.com',
      phone: '+86-138-0000-0000'
    },
    itinerary: {
      id: 'WNDA-001',
      title: 'Wanda Park – Shanghai (Day Ticket)',
      date: '2025-06-15',
      location: 'Shanghai, China'
    },
    tickets: 2,
    qr_code_url: `https://cdn.example.com/tickets/${booking_id}.png`,
    ticket_urls: [
      `https://cdn.example.com/tickets/${booking_id}-1.pdf`,
      `https://cdn.example.com/tickets/${booking_id}-2.pdf`
    ],
    cancellation_policy: 'Free cancellation up to 24 hours before visit',
    can_cancel: true
  });
});

// Helper function
function generateRequestId() {
  return `req_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
}

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Dragon & Garuda API Server running on port ${PORT}`);
  console.log(`Try: http://localhost:${PORT}/v1/itinerary`);
});
```

**Run the server:**
```bash
npm install express cors
node server.js
```

---

## Client Examples

### JavaScript/Fetch

```javascript
// Example 1: Get all itineraries
async function getItineraries() {
  const response = await fetch('https://api.dragongaruda.network/v1/itinerary');
  const itineraries = await response.json();
  console.log(itineraries);
}

// Example 2: Check availability
async function checkAvailability(itineraryId, date) {
  const url = new URL('https://api.dragongaruda.network/v1/availability');
  url.searchParams.append('id', itineraryId);
  url.searchParams.append('date', date);
  
  const response = await fetch(url);
  const availability = await response.json();
  
  if (availability.available) {
    console.log(`${availability.remaining} tickets available`);
  } else {
    console.log('Fully booked');
  }
}

// Example 3: Create a booking
async function createBooking(bookingData) {
  const response = await fetch('https://api.dragongaruda.network/v1/book', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-API-Key': 'your_api_key_here' // Production only
    },
    body: JSON.stringify(bookingData)
  });
  
  if (response.ok) {
    const booking = await response.json();
    console.log('Booking created:', booking.booking_id);
    console.log('Payment URL:', booking.payment_url);
  } else {
    const error = await response.json();
    console.error('Booking failed:', error.error.message);
  }
}

// Example 4: Get order status
async function getOrder(bookingId) {
  const url = new URL('https://api.dragongaruda.network/v1/order');
  url.searchParams.append('booking_id', bookingId);
  
  const response = await fetch(url);
  const order = await response.json();
  
  console.log('Order status:', order.status);
  console.log('Payment status:', order.payment_status);
}

// Usage
getItineraries();
checkAvailability('WNDA-001', '2025-06-15');
createBooking({
  id: 'WNDA-001',
  date: '2025-06-15',
  name: 'Alice Tan',
  email: 'alice.tan@example.com',
  tickets: 2,
  payment_method: 'WeChatPay'
});
getOrder('BK-789123');
```

### Python/Requests

```python
import requests
from datetime import datetime, timedelta

BASE_URL = 'https://api.dragongaruda.network/v1'
API_KEY = 'your_api_key_here'  # Production only

# Example 1: Get all itineraries
def get_itineraries(location=None, category=None):
    params = {}
    if location:
        params['location'] = location
    if category:
        params['category'] = category
    
    response = requests.get(f'{BASE_URL}/itinerary', params=params)
    return response.json()

# Example 2: Check availability
def check_availability(itinerary_id, date):
    params = {
        'id': itinerary_id,
        'date': date
    }
    
    response = requests.get(f'{BASE_URL}/availability', params=params)
    availability = response.json()
    
    if availability['available']:
        print(f"{availability['remaining']} tickets available")
        return availability
    else:
        print("Fully booked")
        return None

# Example 3: Create a booking
def create_booking(booking_data):
    headers = {
        'Content-Type': 'application/json',
        'X-API-Key': API_KEY
    }
    
    response = requests.post(
        f'{BASE_URL}/book',
        json=booking_data,
        headers=headers
    )
    
    if response.status_code == 201:
        booking = response.json()
        print(f"Booking created: {booking['booking_id']}")
        print(f"Payment URL: {booking['payment_url']}")
        return booking
    else:
        error = response.json()
        print(f"Booking failed: {error['error']['message']}")
        return None

# Example 4: Get order status
def get_order(booking_id):
    params = {'booking_id': booking_id}
    response = requests.get(f'{BASE_URL}/order', params=params)
    order = response.json()
    
    print(f"Order status: {order['status']}")
    print(f"Payment status: {order['payment_status']}")
    return order

# Usage
if __name__ == '__main__':
    # Get itineraries
    itineraries = get_itineraries(location='Shanghai')
    print(f"Found {len(itineraries)} itineraries")
    
    # Check availability
    tomorrow = (datetime.now() + timedelta(days=1)).strftime('%Y-%m-%d')
    check_availability('WNDA-001', tomorrow)
    
    # Create booking
    booking_data = {
        'id': 'WNDA-001',
        'date': tomorrow,
        'name': 'Alice Tan',
        'email': 'alice.tan@example.com',
        'tickets': 2,
        'payment_method': 'WeChatPay'
    }
    create_booking(booking_data)
    
    # Get order
    get_order('BK-789123')
```

### cURL

```bash
# Example 1: Get all itineraries
curl -X GET "https://api.dragongaruda.network/v1/itinerary" \
  -H "Accept: application/json"

# Example 2: Filter itineraries by location
curl -X GET "https://api.dragongaruda.network/v1/itinerary?location=Shanghai&category=theme_park" \
  -H "Accept: application/json"

# Example 3: Check availability
curl -X GET "https://api.dragongaruda.network/v1/availability?id=WNDA-001&date=2025-06-15" \
  -H "Accept: application/json"

# Example 4: Create a booking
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

# Example 5: Get order status
curl -X GET "https://api.dragongaruda.network/v1/order?booking_id=BK-789123" \
  -H "Accept: application/json"
```

---

## Mock API Setup

### Creating Mock Data Files

**File: `mock_api/itineraries.json`**
```json
[
  {
    "id": "WNDA-001",
    "title": "Wanda Park – Shanghai (Day Ticket)",
    "description": "Full day access to Wanda Theme Park in Shanghai",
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
      "https://cdn.example.com/wanda-shanghai-1.jpg"
    ],
    "highlights": [
      "Access to all attractions",
      "Free parking",
      "Discounted food voucher included"
    ]
  }
]
```

### GitHub Pages Deployment

**File: `.github/workflows/deploy.yml`**
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./mock_api
```

---

## Testing Examples

### Unit Test (Jest)

```javascript
const request = require('supertest');
const app = require('./server'); // Your Express app

describe('GET /v1/itinerary', () => {
  test('returns list of itineraries', async () => {
    const response = await request(app).get('/v1/itinerary');
    
    expect(response.status).toBe(200);
    expect(Array.isArray(response.body)).toBe(true);
    expect(response.body.length).toBeGreaterThan(0);
  });
  
  test('filters by location', async () => {
    const response = await request(app)
      .get('/v1/itinerary')
      .query({ location: 'Shanghai' });
    
    expect(response.status).toBe(200);
    response.body.forEach(item => {
      expect(item.location).toContain('Shanghai');
    });
  });
});

describe('GET /v1/availability', () => {
  test('returns 400 when id is missing', async () => {
    const response = await request(app)
      .get('/v1/availability')
      .query({ date: '2025-06-15' });
    
    expect(response.status).toBe(400);
    expect(response.body.error.code).toBe('MISSING_REQUIRED_FIELD');
  });
});
```

---

## Best Practices

### Error Handling

```javascript
async function safeApiCall(apiFunction) {
  try {
    const result = await apiFunction();
    return { success: true, data: result };
  } catch (error) {
    if (error.response) {
      // API returned an error
      const apiError = error.response.data.error;
      console.error(`API Error: ${apiError.code} - ${apiError.message}`);
      return { success: false, error: apiError };
    } else {
      // Network or other error
      console.error('Network error:', error.message);
      return { success: false, error: { code: 'NETWORK_ERROR', message: error.message } };
    }
  }
}
```

### Rate Limiting Retry

```javascript
async function apiCallWithRetry(url, options, maxRetries = 3) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    const response = await fetch(url, options);
    
    if (response.status === 429) {
      // Rate limited, check Retry-After header
      const retryAfter = parseInt(response.headers.get('Retry-After') || '60');
      console.log(`Rate limited, waiting ${retryAfter} seconds...`);
      await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
      continue;
    }
    
    return response;
  }
  
  throw new Error('Max retries exceeded');
}
```

---

## Related Documentation
- [API Specification](api_spec.md) – Full API contract
- [Error Handling Guide](../docs/error_handling.md) – Error response patterns
- [Testing Strategy](../docs/testing_strategy.md) – Testing approach

For more examples and implementation guidance, see the project repository.

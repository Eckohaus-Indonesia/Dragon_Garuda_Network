# Testing Strategy – Dragon & Garuda Network

This document outlines the testing approach for the Dragon & Garuda Network API framework across all development stages.

---

## 1. Testing Pyramid

```
                     /\
                    /  \
                   /End-\
                  / to   \
                 / End    \
                /----------\
               / Integration \
              /--------------\
             /      Unit       \
            /------------------\
```

### Test Distribution
- **70% Unit Tests** – Fast, isolated component tests
- **20% Integration Tests** – API endpoint and service integration tests
- **10% End-to-End Tests** – Full user flow validation

---

## 2. Unit Testing

### Scope
Test individual functions, methods, and components in isolation.

### What to Test
- **API request validation** – Input parsing and validation logic
- **Business logic** – Availability calculations, pricing logic
- **Data transformations** – Format conversions (JSON, date formats)
- **Error handling** – Proper error generation and formatting
- **Utility functions** – Helper methods, formatters, validators

### Example Test Cases

```javascript
// Example: Validate date format
describe('validateDateFormat', () => {
  test('accepts valid ISO 8601 date', () => {
    expect(validateDateFormat('2025-06-01')).toBe(true);
  });

  test('rejects invalid date format', () => {
    expect(validateDateFormat('06/01/2025')).toBe(false);
  });

  test('rejects non-date strings', () => {
    expect(validateDateFormat('not-a-date')).toBe(false);
  });
});

// Example: Calculate total price
describe('calculateTotalPrice', () => {
  test('calculates price for multiple tickets', () => {
    const price = calculateTotalPrice(320, 2); // CNY 320 × 2 tickets
    expect(price).toBe(640);
  });

  test('handles zero tickets', () => {
    const price = calculateTotalPrice(320, 0);
    expect(price).toBe(0);
  });
});
```

### Tools & Frameworks
- **JavaScript/Node.js**: Jest, Mocha, Chai
- **Python**: pytest, unittest
- **Go**: testing package, testify
- **Coverage Target**: Minimum 80% code coverage

---

## 3. Integration Testing

### Scope
Test interactions between components and external services.

### What to Test
- **API endpoint responses** – Full request-response cycle
- **Database operations** – CRUD operations and queries
- **External API integration** – OTA APIs, payment providers
- **CDN integration** – Cache behavior and invalidation
- **Authentication flows** – OAuth, API key validation

### Example Test Cases

```javascript
// Example: GET /itinerary endpoint
describe('GET /itinerary', () => {
  test('returns list of itineraries', async () => {
    const response = await request(app).get('/v1/itinerary');
    
    expect(response.status).toBe(200);
    expect(Array.isArray(response.body)).toBe(true);
    expect(response.body.length).toBeGreaterThan(0);
    expect(response.body[0]).toHaveProperty('id');
    expect(response.body[0]).toHaveProperty('title');
    expect(response.body[0]).toHaveProperty('price');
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

// Example: POST /book endpoint
describe('POST /book', () => {
  test('creates booking successfully', async () => {
    const bookingData = {
      id: 'WNDA-001',
      date: '2025-06-15',
      name: 'Alice Tan',
      tickets: 2,
      payment_method: 'WeChatPay'
    };

    const response = await request(app)
      .post('/v1/book')
      .send(bookingData);
    
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('booking_id');
    expect(response.body.status).toBe('pending_payment');
    expect(response.body.amount).toBe(640);
  });

  test('returns 400 for invalid data', async () => {
    const invalidData = {
      id: 'WNDA-001',
      // Missing required fields
    };

    const response = await request(app)
      .post('/v1/book')
      .send(invalidData);
    
    expect(response.status).toBe(400);
    expect(response.body.error.code).toBe('MISSING_REQUIRED_FIELD');
  });
});
```

### Test Environment
- **Mock APIs** – Use mock data for OTA and payment providers
- **Test Database** – Separate database instance with test data
- **Test CDN** – Local cache simulation or staging CDN
- **Test Credentials** – Sandbox API keys for external services

### Tools & Frameworks
- **API Testing**: Supertest, Postman/Newman, REST Assured
- **Database Testing**: In-memory databases (SQLite), Docker containers
- **Mock Services**: Nock, WireMock, MockServer

---

## 4. End-to-End Testing

### Scope
Test complete user workflows from start to finish.

### What to Test
- **Complete booking flow** – Browse → Select → Book → Pay → Confirm
- **Multi-region flows** – China user booking Indonesian park
- **Payment integration** – Full payment cycle with sandbox credentials
- **Error recovery** – Failed payment, retry booking, cancellation
- **Cross-browser compatibility** – Chrome, Safari, WeChat browser

### Example Test Scenarios

**Scenario 1: Successful Booking (China User → Indonesian Park)**
1. User browses itineraries: `GET /itinerary`
2. User checks availability: `GET /availability?id=IDNP-101&date=2025-05-10`
3. User creates booking: `POST /book` with WeChat Pay
4. User completes payment via WeChat Pay sandbox
5. System confirms booking: `GET /order?booking_id=BK-789123`
6. User receives confirmation with QR code

**Scenario 2: Failed Payment Recovery**
1. User attempts booking: `POST /book`
2. Payment fails (simulated network error)
3. User retries payment
4. Payment succeeds
5. System updates booking status to confirmed

**Scenario 3: Fully Booked Date**
1. User checks availability for fully booked date
2. System shows `available: false`
3. User selects alternative date
4. Booking proceeds successfully

### Tools & Frameworks
- **Browser Testing**: Selenium, Puppeteer, Playwright
- **API E2E**: Postman Collections, REST Assured
- **Mobile Testing**: Appium (for mobile apps)
- **Visual Testing**: Percy, Chromatic (for UI changes)

---

## 5. Performance Testing

### Load Testing
Test system behavior under expected load.

**Targets for Production:**
- **Response Time**: < 500ms for 95th percentile
- **Throughput**: 1,000 requests/second per endpoint
- **Concurrent Users**: Support 10,000 simultaneous users

**Test Scenarios:**
- Gradual ramp-up: 0 to 10,000 users over 10 minutes
- Sustained load: 10,000 users for 30 minutes
- Spike test: Sudden increase from 1,000 to 10,000 users

### Stress Testing
Determine system breaking points.

**Test Scenarios:**
- Increase load beyond capacity
- Identify bottlenecks and failure points
- Verify graceful degradation

### Tools
- **Load Testing**: Apache JMeter, k6, Gatling
- **APM**: New Relic, DataDog, Application Insights
- **Infrastructure Monitoring**: Prometheus, Grafana

---

## 6. Security Testing

### Vulnerability Scanning
- **Static Analysis**: SonarQube, ESLint with security plugins
- **Dependency Scanning**: npm audit, Snyk, OWASP Dependency Check
- **Secret Scanning**: GitGuardian, TruffleHog

### Penetration Testing
- **API Security**: OWASP ZAP, Burp Suite
- **Authentication**: Test OAuth flows, token validation
- **Injection Attacks**: SQL injection, XSS, command injection
- **Rate Limiting**: Verify rate limits are enforced

### Security Test Cases
- Test authentication bypass attempts
- Verify input sanitization
- Test authorization boundaries
- Validate HTTPS enforcement
- Test CORS policies

**See also:** [Security Guidelines](security.md)

---

## 7. Testing by Development Stage

### Prototype Stage (Current)
**Focus:** Documentation and API contract validation

- [ ] **Documentation Review** – Ensure API spec completeness
- [ ] **Mock Data Validation** – Verify mock responses match spec
- [ ] **Contract Testing** – Validate JSON schemas
- [ ] **Manual Testing** – Smoke tests for API endpoints

**Tools:** JSON Schema validators, manual API testing (Postman)

### Pilot Stage
**Focus:** Integration with OTA APIs

- [ ] **OTA Integration Tests** – Test Trip.com, Traveloka, Fliggy APIs
- [ ] **Payment Sandbox Tests** – Test Midtrans, WeChat Pay sandbox
- [ ] **End-to-End Flows** – Complete booking flows with test data
- [ ] **CDN Caching Tests** – Verify cache behavior and invalidation

**Coverage Target:** 70% code coverage

### Scale-up Stage
**Focus:** Production readiness

- [ ] **Full Test Suite** – Unit + Integration + E2E tests
- [ ] **Performance Tests** – Load testing with production-level traffic
- [ ] **Security Testing** – Penetration testing and vulnerability scans
- [ ] **Disaster Recovery** – Test backup and restore procedures

**Coverage Target:** 80% code coverage

### Production Stage
**Focus:** Continuous validation

- [ ] **Smoke Tests** – After each deployment
- [ ] **Regression Tests** – Automated on every commit
- [ ] **Monitoring Alerts** – Real-time error detection
- [ ] **Quarterly Security Audits** – Regular penetration testing

**Coverage Target:** 85%+ code coverage

---

## 8. Test Data Management

### Mock Data Strategy
- **Prototype:** Static JSON files in `/mock_api/` directories
- **Pilot:** OTA sandbox data, refreshed nightly
- **Production:** Separate test environment with anonymized production data

### Test Data Requirements
- **Positive Cases** – Valid itineraries, successful bookings
- **Negative Cases** – Invalid dates, fully booked, payment failures
- **Edge Cases** – Boundary values, special characters, concurrent bookings

### Data Refresh
- **Mock APIs:** Update nightly via GitHub Actions
- **Test Database:** Reset before each integration test run
- **Sandbox Credentials:** Rotate quarterly

---

## 9. Continuous Integration (CI)

### Automated Testing Pipeline

```yaml
# Example: GitHub Actions workflow
name: Test Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run unit tests
        run: npm run test:unit
      
      - name: Run integration tests
        run: npm run test:integration
      
      - name: Generate coverage report
        run: npm run test:coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### Quality Gates
- **All tests must pass** before merge
- **Code coverage** must not decrease
- **Security scans** must pass
- **Linting** must pass

---

## 10. Test Reporting

### Metrics to Track
- **Test Coverage** – Overall and per component
- **Test Execution Time** – Identify slow tests
- **Flaky Tests** – Tests that fail intermittently
- **Bug Detection Rate** – Bugs found by testing vs. production

### Reporting Tools
- **Coverage Reports**: Codecov, Coveralls
- **Test Reports**: Allure, Jest HTML Reporter
- **Dashboard**: Jenkins, GitHub Actions dashboard

---

## 11. Testing Checklist for Each Release

**Before Release:**
- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] E2E tests pass for critical flows
- [ ] Code coverage meets threshold (80%+)
- [ ] Security scans pass
- [ ] Performance tests meet targets
- [ ] Manual smoke tests completed
- [ ] Test reports reviewed
- [ ] Known issues documented

**After Release:**
- [ ] Production smoke tests pass
- [ ] Monitoring alerts configured
- [ ] Error rates within normal range
- [ ] Performance metrics validated

---

## 12. Best Practices

### For Test Development
1. **Write tests first** (TDD) for critical business logic
2. **Keep tests independent** – No dependencies between tests
3. **Use descriptive names** – Test name explains what is being tested
4. **Test one thing** – Each test validates a single behavior
5. **Avoid test duplication** – DRY principle applies to tests too
6. **Mock external dependencies** – Don't rely on external services in unit tests
7. **Clean up after tests** – Reset state, close connections

### For Test Maintenance
1. **Review failing tests immediately** – Don't let them accumulate
2. **Refactor tests** with production code
3. **Remove obsolete tests** – Delete tests for removed features
4. **Update tests** when requirements change
5. **Monitor test execution time** – Optimize slow tests

---

## Next Steps

1. **Prototype:** Set up basic test structure and documentation validation
2. **Pilot:** Implement unit and integration tests for core APIs
3. **Scale-up:** Add E2E tests, performance tests, and security testing
4. **Production:** Establish continuous testing and monitoring

For questions about testing strategy, see the [Architecture Guide](architecture.md) or contact the development team.

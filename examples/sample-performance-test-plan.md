# Sample Performance Test Plan – ShopEase E-commerce

> Training example only. All figures are fictional and are not production requirements.

## 1. Application overview
ShopEase is a fictional e-commerce web application. Users can sign in, search the product catalogue, and place orders. The plan does not document a detailed architecture or infrastructure topology.

## 2. Objectives and scope
Evaluate application behavior under expected and elevated user demand. In scope: login, product search, and checkout. Out of scope: payment-provider internal performance.

## 3. Business scenarios

| ID | Scenario | Description | Distribution | Users |
|---|---|---|---:|---:|
| SCN001 | Login | User authenticates to the application | 20% | 100 |
| SCN002 | Product Search | User searches and views products | 50% | 250 |
| SCN003 | Checkout | User submits an order | 30% | 150 |

Scenario distribution is intended to represent the share of virtual users.

### SCN001 – Login
1. Open login page.
2. Enter credentials.
3. Submit login.
4. Verify successful authentication.

### SCN002 – Product Search
1. Open catalogue.
2. Enter search term.
3. Submit search.
4. Open a product detail page.

### SCN003 – Checkout
1. Add a product to cart.
2. Open checkout.
3. Enter delivery details.
4. Submit order.
5. Verify order confirmation.

## 4. Workload model
- Total concurrent users: 500
- Ramp-up: 10 minutes
- Test duration: 60 minutes
- Ramp-down: Not specified
- Think time: 3–5 seconds between user actions
- Pacing: Not specified
- Target TPS/RPS: Not specified

## 5. Performance SLAs
- Login response time: P95 <= 2 seconds
- Product search response time: P95 <= 3 seconds
- Checkout response time: P95 <= 4 seconds
- Error rate: below 1%

CPU and memory thresholds are not specified.

## 6. Test types
- Load test: execute the stated 500-user workload.
- Stress test: increase workload above 500 users to identify capacity limits. The stress-test ramp pattern and stopping criteria are not specified.

Spike, endurance, scalability, and volume tests are not included in this plan.

## 7. Test data
Use test user accounts and product catalogue data. The number of accounts, account uniqueness strategy, product data volume, and data reset/cleanup process are not specified.

## 8. Environment
Testing will use a non-production test environment. Exact environment sizing, application server configuration, database configuration, network topology, and monitoring availability are not specified.

## 9. Entry and exit criteria
Entry: test environment is available and test accounts have been provisioned.
Exit: complete the planned workload and review response-time and error-rate results.

## 10. Open questions
The plan does not specify a target TPS/RPS, ramp-down, pacing, stress-test ceiling, stress-test stop conditions, infrastructure thresholds, or detailed test data preparation.

# CircuitBreaker – Cloud-Native E-Commerce API Gateway

A cloud-native, microservices-based e-commerce application built using **Spring Boot, Spring Cloud Gateway, Netflix Eureka, Resilience4j, and React**.

The project demonstrates how an API Gateway manages communication between microservices and how resilience patterns help maintain application availability when individual services experience failures, delays, or excessive requests.

---

## 1. Project Overview

In a microservices architecture, different business functionalities are developed as independent services. Managing communication, service availability, and failures between these services can become challenging.

This project addresses these challenges by implementing:

- Centralized API routing using Spring Cloud Gateway.
- Service registration and discovery using Netflix Eureka.
- Circuit Breaker with fallback handling.
- Rate Limiting to control incoming requests.
- Bulkhead to restrict concurrent operations.
- TimeLimiter to handle slow operations.
- Distributed tracing using Micrometer and Zipkin.
- A React-based dashboard for monitoring and interacting with the application.

The application contains three business microservices:

1. Product Service
2. Inventory Service
3. Recommendation Service

**Note:** Checkout Service is not part of the current documented implementation.

---

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | Java 21 |
| Backend Framework | Spring Boot 3.5.13 |
| Microservices | Spring Cloud |
| API Gateway | Spring Cloud Gateway |
| Service Discovery | Netflix Eureka |
| Resilience | Resilience4j 2.3.0 |
| Monitoring | Spring Boot Actuator |
| Distributed Tracing | Micrometer Tracing |
| Trace Visualization | Zipkin |
| Frontend | React |
| Frontend Build Tool | Vite |
| Styling | CSS |
| API Testing | Postman |
| Build Tool | Maven |
| Development IDE | Spring Tool Suite / VS Code |

---

## 3. System Architecture

```text
                    React Dashboard
                       Port 5173
                           |
                           |
                    API Gateway
                       Port 8080
                           |
              -------------------------
              |           |           |
              v           v           v
         Product      Inventory   Recommendation
         Service       Service       Service
         :8081         :8082         :8083
              |           |           |
              -------------------------
                           |
                    Eureka Server
                       Port 8761

                 Zipkin Server
                    Port 9411
```

The API Gateway acts as the single entry point for frontend API requests.

Eureka maintains the service registry, allowing services to register themselves and enabling service discovery.

Zipkin provides a visualization of distributed request traces when the required instrumentation and spans are available.

---

## 4. Microservices and Ports

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registration and discovery |
| API Gateway | 8080 | Centralized routing and resilience |
| Product Service | 8081 | Product information and management |
| Inventory Service | 8082 | Product stock and availability |
| Recommendation Service | 8083 | Recommendation-related operations |
| React Dashboard | 5173 | Frontend interface |
| Zipkin | 9411 | Distributed trace visualization |

---

## 5. Main Features

### 5.1 API Gateway

Spring Cloud Gateway provides a centralized entry point for the application.

Responsibilities:
- Routes requests to the appropriate microservice.
- Applies gateway-level filters.
- Handles configured resilience policies.
- Provides centralized request handling.

Configured routes:

| Route | Destination |
|---|---|
| `/api/products/**` | Product Service |
| `/api/inventory/**` | Inventory Service |
| `/api/recommendations/**` | Recommendation Service |

### 5.2 Service Discovery – Netflix Eureka

Eureka allows microservices to register themselves with a central registry.

Benefits:
- Centralized service registration.
- Service discovery.
- Reduced dependence on hardcoded service locations.
- Easier service communication.

Eureka Dashboard:

`http://localhost:8761`

### 5.3 Circuit Breaker

The Circuit Breaker pattern prevents repeated calls to a service that is experiencing failures.

It uses three states:

- **CLOSED:** Requests are allowed normally.
- **OPEN:** Requests are stopped temporarily and the configured fallback is used.
- **HALF_OPEN:** A limited number of requests are allowed to check whether the service has recovered.

The Recommendation Service route uses Resilience4j Circuit Breaker configuration with fallback handling.

The fallback response provides sample recommendation data when the configured fallback is activated. It should not be considered a live recommendation engine.

### 5.4 Rate Limiter

The Rate Limiter controls how many requests a client can send within a specific time window.

Current documented configuration:

- Maximum requests: 5
- Time window: 10 seconds
- Excess requests: HTTP 429 – Too Many Requests

The current implementation uses an in-memory, per-client-IP tracking approach. It is suitable for local demonstration, but it is not a distributed production-grade rate limiter.

### 5.5 Bulkhead

The Bulkhead pattern limits the number of concurrent operations.

Current documented configuration:

- Maximum concurrent calls: 2
- Additional requests are rejected or handled through the configured fallback/error behavior.

This prevents one overloaded operation from consuming all available resources.

### 5.6 TimeLimiter

The TimeLimiter pattern controls how long an asynchronous operation is allowed to run.

Current documented configuration:

- Timeout: 2 seconds

If an operation exceeds the configured timeout, timeout handling is triggered.

### 5.7 Monitoring and Distributed Tracing

The project uses:

- Spring Boot Actuator for application health and metrics endpoints.
- Micrometer Tracing for trace instrumentation.
- Zipkin for visualizing distributed traces.

Zipkin UI:

`http://localhost:9411/zipkin/`

Configured Zipkin endpoint:

`http://localhost:9411/api/v2/spans`

Trace visibility depends on correct instrumentation, service configuration, and successful span reporting.

---

## 6. React Dashboard

The React frontend provides a user-friendly interface to interact with the backend services.

Dashboard areas include:

- **Dashboard:** Application overview and summary.
- **Products:** View and manage product information.
- **Inventory:** View stock and availability information.
- **Recommendations:** Access recommendation-related functionality.
- **Health:** View service health information.
- **Circuit Breaker Testing:** Trigger and observe resilience scenarios.
- **Monitoring / Observability:** View available monitoring information and test results.

Later dashboard improvements discussed for the project include:

- Light and Dark theme switching.
- Last Updated indicator.
- Dynamic browser tab title.
- Improved product management and automatically generated product IDs.
- Expanded inventory display for the product catalogue.

Include these improvements in the final feature list only after confirming they are present and working in your submitted build.

---

## 7. Project Structure

The repository contains the backend microservices and frontend dashboard.

A simplified structure is:

```text
CircuitBreaker/
│
├── Backend/
│   ├── eureka-server/
│   │
│   ├── api-gateway/
│   │   └── src/main/java/com/circuitbreaker/gateway/
│   │
│   ├── product-service/
│   │
│   ├── inventory-service/
│   │
│   └── recommendation-service/
│
└── circuitbreaker-dashboard/
    ├── src/
    │   ├── components/
    │   ├── services/
    │   ├── App.jsx
    │   └── App.css
    │
    ├── package.json
    └── index.html
```

The exact internal package and file names may vary depending on the final repository version.

---

## 8. Prerequisites

Install the following before running the project:

1. Java Development Kit 21.
2. Maven.
3. Node.js and npm.
4. Spring Tool Suite or another Java IDE.
5. Visual Studio Code or another frontend editor.
6. Postman (optional, for API testing).
7. Zipkin server.

Verify Java:

```bash
java -version
```

Verify Maven:

```bash
mvn -version
```

Verify Node.js:

```bash
node -v
```

Verify npm:

```bash
npm -v
```

---

## 9. How to Run the Project

Start the services in the following order.

### Step 1: Start Zipkin

Start your locally configured Zipkin server.

Open:

`http://localhost:9411/zipkin/`

### Step 2: Start Eureka Server

Run the Eureka Server Spring Boot application.

Open:

`http://localhost:8761`

### Step 3: Start Product Service

Run the Product Service application on port `8081`.

### Step 4: Start Inventory Service

Run the Inventory Service application on port `8082`.

### Step 5: Start Recommendation Service

Run the Recommendation Service application on port `8083`.

### Step 6: Start API Gateway

Run the API Gateway application on port `8080`.

Check the Eureka dashboard to verify that the expected services are registered.

### Step 7: Start React Dashboard

Open a terminal inside the frontend directory:

```bash
cd circuitbreaker-dashboard
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

`http://localhost:5173`

---

## 10. API Endpoints

The following routes are configured through the API Gateway:

| API Route | Purpose |
|---|---|
| `/api/products/**` | Product operations |
| `/api/inventory/**` | Inventory operations |
| `/api/recommendations/**` | Recommendation operations |

Example gateway base URL:

`http://localhost:8080`

For exact HTTP methods, request bodies, query parameters, and individual test URLs, refer to the controller implementations and the Postman requests used with the final project version.

---

## 11. Testing and Demonstration

The following scenarios can be used to demonstrate the project.

| Test | Expected Behavior |
|---|---|
| Normal API requests | Requests reach the appropriate services |
| Single service failure | Circuit Breaker observes configured failures |
| Repeated service failures | Circuit Breaker can transition to OPEN |
| Recovery test | Circuit Breaker can transition to HALF_OPEN and then CLOSED |
| Rate Limiter test | Excess requests receive HTTP 429 |
| Bulkhead test | Concurrent operations are restricted |
| TimeLimiter test | Slow operations trigger timeout handling |
| Health check | Actuator reports service health |
| Zipkin tracing | Available distributed traces can be inspected |
| Dashboard test | Frontend communicates with configured gateway APIs |

**Important testing notes:**

- Trigger failures through the configured gateway route to test Circuit Breaker behavior. Calling the fallback endpoint directly does not prove that the Circuit Breaker opened.
- Verify the actual HTTP response and state transitions during testing.
- An Actuator health status of `UP` does not guarantee that every business API works correctly.
- Browser-measured latency and Zipkin trace duration may represent different measurement scopes.

---

## 12. Monitoring URLs

| Tool | URL |
|---|---|
| Eureka Dashboard | `http://localhost:8761` |
| API Gateway | `http://localhost:8080` |
| React Dashboard | `http://localhost:5173` |
| Zipkin UI | `http://localhost:9411/zipkin/` |

Actuator endpoints depend on the configured exposure settings. For example, when enabled:

```text
/actuator/health
/actuator/info
/actuator/metrics
```

Access these through the relevant service or configured gateway route.

---

## 13. Current Limitations

- Product and inventory data may be stored in memory and can reset after service restarts.
- The current Rate Limiter is in-memory and is not shared across multiple gateway instances.
- Zipkin local storage is intended for development and demonstration.
- Monitoring endpoint exposure requires appropriate security configuration before production use.
- The recommendation fallback provides sample data rather than a live recommendation algorithm.
- The project is a local development demonstration, not a complete production deployment.

---

## 14. Future Enhancements

Possible improvements include:

- Integrating a persistent database such as MySQL or PostgreSQL.
- Implementing distributed rate limiting using Redis.
- Adding authentication and authorization.
- Adding centralized logging.
- Introducing Docker and container orchestration.
- Adding automated integration and load testing.
- Improving production monitoring and alerting.
- Implementing a real recommendation algorithm.

---

## 15. Learning Outcomes

Through this project, the following concepts are demonstrated:

- Microservices architecture.
- API Gateway and centralized routing.
- Service registration and discovery.
- Circuit Breaker design pattern.
- Rate Limiting.
- Bulkhead isolation.
- Timeout management.
- Application health monitoring.
- Distributed tracing.
- React-based dashboard development.
- API testing and failure simulation.

---

## 16. Conclusion

CircuitBreaker demonstrates how a cloud-native microservices application can manage service communication and improve resilience through an API Gateway, Eureka service discovery, and Resilience4j patterns.

The project also provides a React dashboard for interacting with the services and observing application behavior.

It combines backend microservices, resilience mechanisms, monitoring, and frontend development into one practical demonstration of modern cloud-native application design.

---

**Project Name:** CircuitBreaker – Cloud-Native E-Commerce API Gateway  
**Backend:** Java 21, Spring Boot, Spring Cloud  
**Frontend:** React, Vite, CSS  
**Resilience:** Resilience4j  
**Service Discovery:** Netflix Eureka  
**Monitoring:** Actuator, Micrometer, Zipkin
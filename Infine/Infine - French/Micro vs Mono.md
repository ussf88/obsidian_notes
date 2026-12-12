## 1️⃣ Monolith vs Microservices (definition + pros/cons)

### Monolith

- One **single application**:
    
    - One codebase
        
    - One deployable unit (one EXE, one web app, one big API)
        
- All modules (users, orders, billing…) are inside the same app/process.
    

Pros:

- Simple to start.
    
- Easy to debug (one process).
    
- Simple database: one DB, easy transactions.
    
- Fewer moving parts.
    

Cons:

- Grows into a “big ball of mud” = strong coupling.
    
- Harder to scale **only one part** (you scale everything together).
    
- Deploy = redeploy the whole thing.
    
- Changes by many teams in the same codebase = conflicts, tight coordination.
    

---

### Microservices

- System split into **many small independent services**:
    
    - Each service has its **own codebase**
        
    - Often its **own database** (or schema)
        
    - Deployed **separately**
        

Example:

- `UserService`, `OrderService`, `PaymentService`, `NotificationService`, etc.
    

Pros:

- Independent deploys (change one service, redeploy just that).
    
- Scale only what needs it (scale `OrderService` more if heavy).
    
- Better isolation of responsibilities (bounded contexts).
    

Cons:

- Much more **infrastructure complexity** (network, monitoring, routing).
    
- **Distributed system**: network failures, timeouts, retries.
    
- Data consistency is harder (no big ACID transaction across services).
    
- More DevOps: CI/CD per service, config, logging, tracing, etc.
    


---

## 2️⃣ Microservices Basics in .NET

What does a typical microservice look like in .NET?

Usually:

- **ASP.NET Core Web API** project
    
- Own **domain logic + controllers**
    
- Own **database** (SQL Server, PostgreSQL, Mongo, …)
    
- Hosted in:
    
    - Docker container
        
    - VM, Kubernetes, App Service, etc.
        

Key ideas:

- **One microservice = one bounded context** (high-level DDD idea).
    
    - e.g. `Orders`, `Billing`, `Identity` each as separate service.
        
- Services do **not** share the same DB tables.
    
- Code reuse via:
    
    - Shared **NuGet packages** for DTOs / base libs (careful with coupling)
        
    - NOT via reaching into each other’s DB.
        


---

## 3️⃣ Communication Between Microservices

Two big styles:

### 🔁 1. Synchronous communication (request/response)

- Typically HTTP calls:
    
    - REST (JSON over HTTP)
        
    - Or gRPC (binary over HTTP/2, faster, typed)
        

Example:

- `OrderService` calls `PaymentService` via HTTP:
    
    - `POST https://payment/api/payments`
        

In .NET:

- Use `HttpClient` / typed clients to call other services.
    
- Or gRPC client if you use gRPC.
    

Pros:

- Simple mental model: “I call them, they answer.”  
    Cons:
    
- Tighter coupling in time: if PaymentService is down, OrderService is impacted.
    
- Need timeouts, retries, circuit breakers.
    

---

### 📬 2. Asynchronous communication (messaging, events)

- Services talk via a **message broker**:
    
    - RabbitMQ, Kafka, Azure Service Bus, etc.
        
- Patterns:
    
    - Commands: “Do X”
        
    - Events: “X happened”
        

Example:

- `OrderService` creates an order → publishes event `OrderCreated`.
    
- `NotificationService` listens and sends an email.
    

Pros:

- Better decoupling (sender doesn’t wait for receiver).
    
- Good for workflows, eventual consistency.  
    Cons:
    
- Harder to reason about flows.
    
- Need idempotency & retry handling.
    


---

## 4️⃣ Infrastructure Around Microservices (Section 6 from roadmap)

High-level pieces you should know the names of:

### 🧷 API Gateway

- Single entry point for external clients:
    
    - `https://api.company.com`
        
- Routes requests to different microservices:
    
    - `/orders/**` → OrderService
        
    - `/payments/**` → PaymentService
        
- Can also handle:
    
    - Auth, rate limiting, caching, logging, rewrites.
        

In .NET world:

- Could be **YARP** (Reverse Proxy for .NET), Nginx, Azure API Management, etc.
    

Interview sentence:

> “We put an API Gateway in front of the microservices as a single entry point. It routes requests to the right service and can handle things like authentication and rate limits.”

---

### 🧭 Service Discovery

Services need to know **where other services are**.

- In simple setups: just config (`appsettings.json` with URLs).
    
- In more dynamic setups:
    
    - Kubernetes DNS
        
    - Consul, Eureka, etc.
        
## 🚪 What an API Gateway Is

- **Single entry point**: Instead of clients calling each microservice directly, they call the gateway.
    
- **Routing**: The gateway forwards requests to the correct microservice (Orders, Payments, HR, etc.).
    
- **Cross‑cutting concerns**: It centralizes things like authentication, rate limiting, logging, caching, and retries.
    
- **Decoupling**: Clients don’t need to know where services live or how they scale — they just talk to the gateway.
    
- **Protocol translation**: It can expose REST/HTTP to the outside world while internally using RabbitMQ, gRPC, or other protocols.
in practice, an **API Gateway in .NET** is usually just another **ASP.NET Core Web API project** that you add to your solution.
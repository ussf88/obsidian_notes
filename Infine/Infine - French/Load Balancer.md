### 1️⃣ Fundamentals: What is a Load Balancer?
## Scaling 
Scaling is the ability of a system, network, or process to handle a growing amount of work or demand. Essentially, it's about managing **growth** and **performance** as the workload increases.
### 1. Vertical Scaling (Scaling Up)

Vertical scaling means **adding more resources to an existing single machine** or server.

- **Action:** Increasing the capacity of a single node.
    
- **Examples:** Upgrading the server's **CPU** (e.g., from 8 cores to 16 cores), adding more **RAM** (e.g., from 32GB to 64GB), or increasing disk speed (e.g., swapping an HDD for an SSD).
### 2. Horizontal Scaling (Scaling Out)

Horizontal scaling means **adding more identical machines or nodes** to a system and distributing the workload across them.

- **Action:** Increasing the number of nodes in a resource pool.
    
- **Examples:** Adding a second or third **web server** behind a **load balancer**, or adding multiple **database replicas** (shards) to distribute read/write operations.
    
- **Pros:** Offers **high availability** (if one node fails, others take over) and is practically **limitless** (you can keep adding machines).

- A **load balancer** is a component that sits **in front of multiple servers** and distributes incoming requests between them.
    
- Why we use it:
    
    - High availability
        
    - Horizontal scaling
        
    - Zero-downtime deployments (rotate nodes).
        

---

### 2️⃣ Types & Algorithms
## Types of Load Balancers

### 🧱 Layer 4 (L4) Load Balancer – Transport level

### 🌐 Layer 7 (L7) Load Balancer – Application level

So it can do things like:

- Route `/api/orders` → OrderService
    
- Route `/api/payments` → PaymentService
    
- Apply sticky sessions, path rewriting, etc.
    

**Examples:**

- Nginx
    
- IIS ARR
    

**Use with .NET:**

- Classic: multiple ASP.NET Core instances behind Nginx / IIS / Azure ALB.
    

## 3️⃣ Load Balancing Algorithms

This is something interviewers love to ask.

### 🔄 1. Round Robin

- Each new request goes to the next server in a circle.
    

Example with 3 nodes:  
1st req → Node 1  
2nd → Node 2  
3rd → Node 3  
4th → Node 1 again, etc.

✅ Simple  
✅ Good when servers are similar

---

### ⚖️ 2. Least Connections

- Request goes to the server with the **fewest active connections**.
    

Good when:

- Requests have different processing times.
    
- Some nodes may be more loaded than others.
    

---

### 🔢 3. Weighted (Weighted Round Robin / Weighted Least Connections)

- Give more traffic to **stronger servers**.
    

Example:

- Node A (powerful) → weight 3
    
- Node B (weaker) → weight 1
    

Traffic roughly: 75% to A, 25% to B.

---

### 5️⃣ Health Checks

Super important concept.

- LB regularly **pings each backend** (HTTP GET `/health`, `/ping`, etc.).
    
- If a node doesn’t respond or returns bad status → marked **unhealthy**.
    
- LB **stops sending traffic** there until it’s healthy again.
    

With .NET:

- You often expose a simple health endpoint:
    
    - `/health`
        
    - `/alive`
        
- Implemented with ASP.NET Core Health Checks middleware or a simple controller.
    

---

### 3️⃣ Typical .NET Architectures with Load Balancers

## Common .NET + Load Balancer Setups

Think in two big buckets:

- **On-prem / classic enterprise**
    
- **Cloud (Azure / AWS)**
    

---

### 🏢 1) Classic On-Prem .NET (IIS, Windows, F5/Nginx/HAProxy)

#### Old-school ASP.NET / ASP.NET MVC

Client
  ↓
Hardware / software LB (F5 / HAProxy / Nginx / IIS ARR)
  ↓
Multiple IIS servers running your .NET app
  ↓
SQL Server / other DB


- Each IIS node runs the same web app.
    
- LB spreads traffic between them (round robin / least connections).
    
- Health checks: `/health` or `/` or a special ping page.

---

### 🌐 2) ASP.NET Core: Kestrel behind a Reverse Proxy / LB

ASP.NET Core has its own web server: **Kestrel**.

In production, you almost never expose Kestrel directly – you put it behind a reverse proxy / LB:

Client
  ↓
Nginx / Apache / IIS / Cloud LB  (L7 load balancer + reverse proxy)
  ↓
Kestrel (ASP.NET Core app) instance #1
Kestrel (ASP.NET Core app) instance #2

---

### 4️⃣ Sessions, State & Load Balancing


If your session/state is in memory **only on A**, requests hitting B/C won’t see it.

So either:

- The user “loses” session
    
- Or things behave randomly
    

That’s the core problem.

---

## 4.1 Stateless services = ideal with load balancers

**Best practice**: make your API as **stateless** as possible.

Stateless = each request contains everything the server needs (JWT token, data, etc.), and the server doesn’t rely on in-memory per-user state.
Example:
- Store auth data in **JWT token**, not in server session.
- Store app state in DB / Redis, not in local memory.


---

## 4.2 If you _must_ have session/state

Two main approaches:

### 🧠 Option 2 – Central Session / Distributed Cache (Preferred)

You move session/state **out of the individual node** into a **shared store**:
- SQL Server
- Redis
- Distributed cache
---

### 5️⃣ Concrete Config Examples (.NET-focused)

Not full production configs, but enough to talk comfortably:

- Simple **Nginx config** to load-balance 2 Kestrel instances.
    
- Simple **IIS ARR** description (no giant XML, just concept + steps).
    
- ASP.NET Core bits:
    
    - Using Kestrel behind reverse proxy.
        
    - `UseForwardedHeaders` for `X-Forwarded-For`, `X-Forwarded-Proto`.
        
- Health check endpoint (`/health`) and how LB uses it.
    
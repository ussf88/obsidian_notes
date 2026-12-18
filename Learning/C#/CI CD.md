


![[Pasted image 20261217235216.png]]

![[Pasted image 20261217235451.png]]

# Clean Arch
- **Domain (center):** Depends on nothing. Holds entities, value objects, domain events, and core invariants/rules.
    
- **Application:** Depends on Domain. Holds use cases (e.g., `AddUser`) and defines the contracts/interfaces it needs from the outside world (repositories, email senders, clock/ID generators).
    
- **Infrastructure:** Depends on Domain and Application. Implements the driven interfaces (EF/SQL/NoSQL, SMTP/SendGrid, logging, external APIs) and maps persistence models to domain entities.
    
- **Presentation (outer layer):** Sits alongside Infrastructure and depends on Application. Triggers use cases/commands/queries and maps results to HTTP/UI/CLI responses.
![[Pasted image 20261218001058.png]]


# Profilling
**What they do:** profilers show where your app actually spends time and memory, so you fix real bottlenecks instead of guessing.

**What they help you find:**

- **CPU hotspots:** which methods use the most time
- **Memory problems:** leaks, excessive allocations, large objects, GC pressure (frequent Gen 2 collections)
- **Slow I/O:** DB queries, HTTP calls, blocking or lock contention, thread pool starvation
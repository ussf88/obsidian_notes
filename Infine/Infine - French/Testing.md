# ⭐ 1️⃣ What is Software Testing?

### ✔ Simple

Checking that code works as expected.

### ✔ Interview sentence

> “Software testing verifies that the system behaves correctly and that new changes do not break existing features.”

---

# ⭐ 2️⃣ Why do we test?

- Prevent bugs
    
- Ensure stability
    
- Catch regressions
    
- Make refactoring safe
    
- Document behavior
    
- Speed up development
    
- Increase confidence
    

### ✔ Interview sentence

> “We test to find bugs early, avoid regressions, and make sure the codebase remains stable as it evolves.”

---

# ⭐ 3️⃣ Types of Tests (SUPER IMPORTANT)

### 📌 **Unit Test**

- Tests **one small piece** of code
    
- No database, no API, no file system
    
- Fast, isolated
    

Example: testing a method:

`int Add(int a, int b)`

### 📌 **Integration Test**

- Tests integration between components
    
- May use database, file system, HTTP
    

Example:

- Controller + Service + Repository + DB (in memory or real)
    

### 📌 **System Test / E2E**

- Tests the **whole system** externally
    
- UI tests, API tests, automation through tools like Selenium
    

Example:

- Clicking through UI, checking flows
    

---

# ⭐ 4️⃣ What is a Regression?

### ✔ Simple

A **regression** is when something that used to work becomes broken after a change.

### ✔ Interview sentence

> “A regression is the unintentional breaking of existing functionality after new changes.”

Example:  
You update calculation logic → invoice total becomes wrong.

---

# ⭐ 5️⃣ What is a Non-Regression Test?

### ✔ Simple

A test that ensures old features still work after changes.

### ✔ Interview sentence

> “A non-regression test ensures that a new change does not break previously working functionality. It is usually implemented through automated unit and integration tests.”

### 🔥 What interviewers want you to say:

- Non-regression is not a _type_ of test
    
- It’s a **goal**
    
- Achieved by **re-running all automated tests** before merging changes
    
- CI/CD pipelines are used to enforce non-regression
    

---

# ⭐ 6️⃣ AAA Pattern (MOST IMPORTANT PRACTICAL CONCEPT)

AAA = **Arrange → Act → Assert**

### ✔ Simple Explanation

Structured way to write clean tests:

#### 🟦 Arrange

Setup objects, data, mocks

#### 🟥 Act

Call the method under test

#### 🟩 Assert

Verify result or behavior

---


### ✔ Interview sentence

> “AAA pattern keeps tests readable by separating setup, execution, and verification.”

---

# ⭐ 7️⃣ Test Pyramid (Important High-Level Concept)

The test pyramid shows how many of each test you should have.

        `UI / E2E Tests   (Few)     Integration Tests    (Some)   Unit Tests             (Most)`

### ✔ Interview sentence

> “Most tests should be fast unit tests. Integration tests validate interactions, and UI tests sit at the top with fewer but broader checks.”

# Mocking :
This creates a fake implementation of the interface.
# **Difference Between Mock, Stub, Fake** (Interview MUST)

### ✔ Stub

- Provides data
    
- No behavior verification
    
- Example: return values for dependencies
    

### ✔ Mock

- We **verify interactions**
    
- Example: Received(), DidNotReceive()
    

### ✔ Fake

- Simplified working implementation
    
- Example: in-memory repository
    

### Interview sentence:

> “A stub provides data, a mock verifies behavior, and a fake is a lightweight real implementation.”

# Testing HTTP client 
## 3. Using `IHttpClientFactory` (The Recommended Best Practice)

This is the **preferred, modern, senior-level approach** in ASP.NET Core because it solves the problems of socket exhaustion and stale DNS entries while integrating perfectly with the Dependency Injection (DI) system and testability.

|**How it's Used**|**Advantages**|**Disadvantages**|
|---|---|---|
|The consuming service receives an `HttpClient` instance from a registered factory via constructor injection.|**Solves Socket Exhaustion:** The factory uses a pooled `HttpMessageHandler` underneath, reusing connections efficiently.|**Requires Setup:** You must configure the named or typed client in `Program.cs`, which is slightly more complex than simple instantiation.|
||**Solves DNS Cache:** The factory's handler lifetime is managed, ensuring the handler is periodically recreated to pick up fresh DNS changes.|**Configuration Complexity:** Using named clients can sometimes lead to runtime errors if the consuming service asks for a name that hasn't been registered.|
||**Central Configuration:** Allows you to configure things like base addresses, timeouts, and headers **globally** for specific types of clients in one location (`Program.cs`).||
||**Testability (Major Advantage):** The factory is designed to facilitate mocking the underlying **`HttpMessageHandler`**, allowing for complete, isolated unit testing of the consuming service.||

### **`IHttpClientFactory` Implementation Types**

The factory can be implemented in two primary ways:

1. **Named Clients:** Clients are configured by a string key (e.g., "GitHubClient"). The consuming service injects `IHttpClientFactory` and manually calls `CreateClient("GitHubClient")`.
	1.  ```c#
	   // 1. Register the factory and configure the client by name
	builder.Services.AddHttpClient("GitHubClient", client =>
	{
	    client.BaseAddress = new Uri("https://api.github.com/");
	    client.DefaultRequestHeaders.Add("Accept", "application/json");
	    client.Timeout = TimeSpan.FromSeconds(15);
	});
	// You can register another client with a different name/config:
	// builder.Services.AddHttpClient("WeatherClient", client => { ... });
	// to resolve it 
	private readonly IHttpClientFactory _httpClientFactory; // Inject the factory itself 
	public GitHubFetcherService(IHttpClientFactory httpClientFactory) { _httpClientFactory = httpClientFactory; } 
	public async Task<string> GetUserReposAsync(string username) { 
	// Use the string name to create the client instance 
	HttpClient client = _httpClientFactory.CreateClient("GitHubClient");
	}
	   ```
	
    
2. **Typed Clients (Recommended):** You create a small client class (e.g., `GitHubService`) that consumes the `HttpClient` via its constructor. This service is registered with the factory, and the service itself is injected into consuming classes. This is the **cleanest** and most testable design.
     ```c#
// 1. Register the typed client (registers GitHubService as Transient)
// You can configure the client here (preferred)
builder.Services.AddHttpClient<IGitHubService,GitHubService>(client =>
{
    client.BaseAddress = new Uri("https://api.github.com/");
    client.DefaultRequestHeaders.Add("Accept", "application/vnd.github.v3+json");
});
// http service
public class GitHubService : GitHubService
{
    private readonly HttpClient _httpClient;

    // The factory injects an HttpClient instance into the constructor
    public GitHubService(HttpClient httpClient)
    {
        _httpClient = httpClient;
        // BaseAddress and headers CAN be set here, but Program.cs is cleaner
    }

    // Encapsulated method
    public async Task<string> GetAspNetCoreDocsBranchesAsync()
    {
        // No need to call client.CreateClient() or worry about the base address
        var response = await _httpClient.GetAsync("repos/dotnet/AspNetCore.Docs/branches");
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync();
    }
}
```

## 🧩 Section 1 – EF Core Testing (Fast + Practical)

You need **just enough** to:

- Explain **how you test data access**
    
- Choose between **InMemory / SQLite / real DB**
    
- Answer “_Do you mock DbContext or not?_”
    

### 1️⃣ Key idea: 3 ways to test EF Core

**You say this in interview:**

> “For EF Core I prefer real EF, not mocking DbContext.  
> For fast tests I use an in-memory database (SQLite or EF InMemory).  
> For full integration I use a real SQL Server / Testcontainers.”

3 levels:

1. **Unit-ish**: service logic with **repository mocked** (no EF involved).
    
2. **EF integration**: using **InMemory or SQLite in-memory**.
    
3. **Full integration**: real DB (local SQL, Docker, Testcontainers).

### Should you mock DbContext?

Short answer for interview: **“Almost never.”**

You say:

> “I don’t like mocking DbContext, because it’s complex and tightly coupled.  
> I prefer testing EF Core with an in-memory database (InMemory/SQLite) and mocking at a higher level – e.g., mocking the repository when testing services.”

### Which tests run where?

Quick mental model:

- **On each PR / push**:
    
    - ✅ Fast unit tests
        
    - ✅ A subset of integration tests
        
- **Nightly / scheduled**:
    
    - ✅ Full integration suite
        
    - ✅ UI/E2E tests (Selenium, Playwright, etc.)
        

Say something like:

> “For fast feedback we run all unit tests and some key integration tests on each PR. Heavier tests (UI, full DB, external services) can run nightly or before release.”

“We have a non-regression suite based on golden reference data. We trigger real jobs and compare the resulting database state against expected reference data to detect regressions.”
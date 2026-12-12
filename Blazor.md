## 🧭 **Blazor – Day 1 Roadmap (Interview-Focused)**

### 1️⃣ Big Picture & Positioning
- Blazor is a **frontend UI framework** in ASP.NET Core
    
- It allows building **interactive web apps using C#**
    
- It uses **component-based architecture**
    
- It competes with **React / Angular / Vue**, not MVC
    
- Blazor handles:
    
    - UI rendering
        
    - State
        
    - Events
        
- Backend logic still lives in **ASP.NET Core Web APIs**
    
- HTML & CSS are still used
    
- JavaScript is optional via **JS interop**

---

### 2️⃣ Blazor Hosting Models

- Blazor Hosting Models
    
      
    Blazor supports **two main hosting models**, which define **where C# code runs**.  
    
- 1️⃣ Blazor Server
- UI logic runs **on the server**
- Browser receives:

- Initial HTML
- A small JavaScript runtime

- Uses **SignalR** (persistent connection)
- User interactions:

- JS captures events
- Events are sent to the server
- Server executes C# code
- Only **DOM diffs** are sent back
    
      
    ✔ No full page reload  
      
    ✔ Stateful components  
      
    ✔ Interactive (SPA-like)  
      
    ❌ Requires constant connection  
      
    ❌ Server scalability impact  
      
    
    ---
    

- 2️⃣ Blazor WebAssembly (WASM)
- UI logic runs **inside the browser**
- C# runs on a **.NET runtime compiled to WebAssembly**
- Communicates with backend via **HTTP APIs**
- Similar to React / Angular architecture
    
      
    ✔ Scales well  
      
    ✔ Works offline (partial)  
      
    ✔ True client-side SPA  
      
    ❌ Larger initial load  
      
    ❌ Runtime + assemblies must be downloaded  
      
    
    ---
    
- Blazor Server ≠ MVC
- MVC:

- Sends full HTML on each request
- Stateless

- Blazor Server:

- Sends HTML once
- Uses SignalR
- Sends events + DOM diffs
- Preserves state
    
      
    👉 Blazor Server is interactive because it **does not send new HTML pages** on each action.  
      
    
    ---
    

- `@onclick` and JavaScript
- Browsers **cannot execute C#**
- Blazor does **not translate C# to JavaScript**
- JavaScript is used only as a **transport layer**
    
      
    What happens:  
    
- JS captures the browser event
- JS forwards the event to Blazor
- C# executes in:

- the server (Blazor Server)
- the WASM runtime (Blazor WASM)

- UI updates are sent back
    
      
    👉 JS does **not** contain business logic  
      
    👉 C# never becomes JS  
      
    
    ---
    
- What is WebAssembly (WASM)
- WebAssembly is a **binary execution format**, not a language
- Designed to run fast, safe code in browsers
- Supported **natively by all modern browsers**
- Comparable to:

- JVM bytecode
- .NET IL (but for browsers)
    
      
    
    ---
    

- Can any language compile to WebAssembly?
- In theory: **yes**
- In practice: only languages with WASM compilers
- Examples:

- C / C++
- Rust
- Go
- C#

- C# runs via a **.NET runtime compiled to WASM**
    
      
    
    ---
    
- Do browsers support WebAssembly natively?
    
      
    ✅ Yes  
    
- Chrome, Edge, Firefox, Safari
- No plugins
- No installation
    
      
    
    ---
    
- Do we download the whole .NET runtime?
    
      
    ❌ **No**  
      
    What is downloaded in Blazor WASM:  
    
- A **trimmed .NET runtime**
- Only required assemblies
- Compressed (Brotli/Gzip)
    
      
    Typical sizes:  
    
- Small app: **2–3 MB**
- Medium app: **5–10 MB**
- Large app: **10–20 MB**
    
      
    ✔ Cached  
      
    ✔ Downloaded once
    

---

### 3️⃣ Project Structure Basics

- ### 1 `App.razor` — root component

**Role:**

- The **root component** of the Blazor app
    
- Defines:
    
    - Routing
        
    - Which component gets rendered based on URL
        

Typical responsibilities:

- `<Router>`
    
- `<RouteView>`
    
- Error handling / NotFound UI
    

👉 Think of it as:

> “The component that decides _which page to show_”

---

### 4️⃣ `MainLayout.razor` — layout shell

**Role:**

- Defines the **global layout**:
    
    - Header
        
    - Navbar
        
    - Footer
        
- Wraps all pages
    

Uses:

- `@Body` → placeholder for page content
    

Example mental model:

> Layout = master page  
> Pages = content injected inside

👉 Multiple layouts are possible, but `MainLayout` is default.

---

### 5️⃣ Pages folder

**Role:**

- Contains **routable components**
    
- Each page:
    
    - has `@page "/route"`
        

👉 Pages are just **components with routes**

---

### 6️⃣ Shared / Layouts folder

**Role:**

- Reusable UI components:
    
    - Layouts
        
    - NavMenu
        
    - Headers
        
    - Footers
        

👉 Not routable by default  
👉 Used _inside_ pages
    

---

### 4️⃣ Razor Syntax Fundamentals

## 📝 Ultra-Clean Recap (Save This)

### Razor Syntax Fundamentals

- Razor = **HTML + C#**
    
- C# is introduced using `@`
    
- Inline Razor supports:
    
    - Expressions
        
    - `if` statements
        
    - `foreach` loops
        
    - Ternary expressions
        
- Complex logic and declarations go in `@code`
    
- `@code` is compiled as a **C# class**
    
- Markup can directly access members of `@code`
    

---

###  5📝 Recap (Save This)

- A Blazor component = **HTML markup + C# state/logic** (reusable UI unit)
    
- Every `.razor` file defines a component
    
- Page vs Component:
    
    - Page = component with `@page "/route"`
        
    - Component = usually no route, used inside others
        
- Naming:
    
    - PascalCase file name
        
    - File name maps to component tag
        
- `_Component` naming is just a **convention** to signal reuse (not enforced)

---

### 6️⃣ Routing

- - In Blazor, routing selects a **component with `@page`**
    ## Difference: routable vs non-routable components

### Routable component (Page)

- has `@page`
    
- can be loaded by URL
    
- appears in `/Pages` typically
    

### Non-routable component

- no `@page`
    
- used inside other components/pages
    
- appears in `/Shared` / `/Components` typically
- `@page "/route"` makes a component **routable** (a page)
    
- Route parameters:
    
    - defined in URL: `/users/{id}`
        
    - received via `[Parameter]`
        
    - can be typed: `{id:int}`
        
- Routable vs non-routable:
    
    - routable = has `@page`, URL-accessible
        
    - non-routable = no `@page`, used via composition (`<Comp />`)
        

💡## Navigation (what you should know quickly)

You navigate in 2 common ways:

- Declarative links:
    
    - `NavLink` (active link styling)
        
- Programmatic navigation:
    
    - `NavigationManager.NavigateTo("/path")`
    

---

### 7️⃣ Component Parameters (Props)

- Parent passes data to child using component attributes
- <MyButton text="Click me"></MyButton>
    
- Child receives values via `[Parameter]` properties
- [Parameter]  
	public string text { get; set; }
    
- Data flow is **one-way: Parent → Child**
    
- Parent should own state (“single source of truth”)
    
- Child should **not mutate parent state** because:
    
    - unpredictable flow
        
    - harder debugging
        
    - re-render issues
        
    - breaks reusability/encapsulation
        
- Correct approach:
    
    - child notifies (event)
        
    - parent updates state

---

### 8️⃣ State & Data Flow

- ## The most important mental model: rendering is a function of state

Think:

> UI = f(state)

Change state → UI should change
    

---

### 9️⃣ Two-Way Binding

- ## Recap (Save This)

- `@bind` is **syntax sugar**: it wires input value + change event automatically
    
- Use it mainly for **form fields** and simple local state
    
- Prefer explicit `value + @onchange/@oninput` when you need control
    

---

### 🔟 Events & EventCallback

- - `EventCallback` → callback with **no argument**
    
- `EventCallback<T>` → callback with **one argument of type `T`**
    

---

### 1️⃣1️⃣ Component Lifecycle

### Recap — Blazor Component Lifecycle

- **Lifecycle =** how a component is created → rendered → updated → destroyed.
    

**Main methods (what + when + why):**

1. **`OnInitialized / OnInitializedAsync`**
    
    - Runs **once** (first time component is created).
        
    - Use for: **initial setup**, first API call, default state.
        
2. **`OnParametersSet / OnParametersSetAsync`**
    
    - Runs **every time parameters arrive/change** from parent (also first time).
        
    - Use for: **reload/update** when `[Parameter]` values change (ex: `Id`).
        
3. **`OnAfterRender / OnAfterRenderAsync(firstRender)`**
    
    - Runs **after the HTML is rendered**.
        
    - Use for: **JS interop**, focus input, DOM-dependent stuff.
        
    - `firstRender == true` only the first render.
        
4. **`ShouldRender()`**
    
    - Called before rendering to decide if it should re-render.
        
    - Use for: **performance** (skip unnecessary re-renders).
        
5. **`Dispose / DisposeAsync`**
    
    - Runs when component is **removed**.
        
    - Use for: **cleanup** (timers, event subscriptions, cancel requests).
        

**Order (first load):**  
`OnInitialized → OnParametersSet → Render → OnAfterRender(firstRender:true)`

**Order (params change):**  
`OnParametersSet → Render → OnAfterRender(firstRender:false)`

---

### 1️⃣2️⃣ Imports & Code Organization

- Imports inside components
    
- `_Imports.razor`
    
- Namespaces
    
- Code-behind pattern (partial classes)
    

---

### 1️⃣3️⃣ Mental Model (Very Important)

- `@code` as a class
    
- Variables & visibility
    
- What needs to be a parameter vs local state
    
- How Blazor tracks changes
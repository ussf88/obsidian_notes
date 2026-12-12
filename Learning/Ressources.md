### 1️⃣ Stack vs Heap 
### 🧱 Stack

- Used for:
    
    - Method **parameters**
        
    - **Local variables** (short-lived)
        
    - Return addresses (call frames)
        
- Very fast, managed like a pile:
    
    - When a method is called → a **stack frame** is pushed
        
    - When the method returns → that frame is popped and all its locals disappear
        

You **never** manually free the stack. It’s automatic with method calls.

---

### 🗃 Heap

- Used for:
    
    - **Objects** (reference types)
        
    - Some value types when they’re _inside_ objects, arrays, etc.
        
- Allocated and freed by the **Garbage Collector** (GC).
    
- Slower than stack access, but flexible: objects can outlive the method that created them
    

---

### 2️⃣ Managed Memory & the Garbage Collector

### 2.1 What does “managed memory” mean?

In .NET, **you don’t manually free memory** like in C/C++ (`free`, `delete`).

Instead:

- You use `new` to allocate objects on the heap.
    
- The **Garbage Collector (GC)** automatically frees memory when objects are no longer used.
    

So:

> “Managed memory” = memory allocated and cleaned up automatically by the .NET runtime.

---

### 2.2 High-level view of the GC

The GC’s job:

1. Find **objects that are no longer reachable** from your code.
    
2. Free their memory.
    
3. Compact the heap (for some segments) to reduce fragmentation.
    

Key idea:

- GC tracks **roots**:
    
    - Local variables on the stack
        
    - Static fields
        
    - CPU registers
        
- Anything not reachable from these roots is considered **garbage**.
    

You don’t tell the GC “free this now” — it decides **when**.

---

### 2.3 Generations: Gen 0, 1, 2 (+ LOH)

To be efficient, the GC is **generational**:

- **Generation 0**: newest, short-lived objects  
    (e.g. temporary lists, small objects created in a method)
    
- **Generation 1**: survived at least one collection
    
- **Generation 2**: long-lived objects (singletons, caches, etc.)
    

Why?

Because in most apps:

> Most objects die young, few objects live long.

So:

- GC collects **Gen 0** very often (cheap).
    
- If needed, it also collects Gen 1.
    
- Gen 2 collections are **rarer** and more expensive.
    

There’s also the **Large Object Heap (LOH)**:

- Huge objects (e.g. arrays > 85 KB) go there.
    
- Collected less often, compaction is more expensive.
    

Interview sentence:

> “.NET uses a generational GC with Gen0, Gen1, and Gen2. Short-lived objects are collected frequently in Gen0, while long-lived objects move to higher generations. This makes GC efficient because most objects die young.”

---

### 2.4 When does GC run?

Important:

❌ It does _not_ run when a method ends.  
❌ It does _not_ immediately free an object when it goes “out of scope”.

GC runs:

- When the **managed heap is under memory pressure**
    
- When there are **many allocations**
    
- Sometimes explicitly triggered by the runtime or framework
    

You _can_ call `GC.Collect()`, but:

- ❌ It’s usually a bad idea.
    
- It forces a collection **even if not needed**.
    
- It can **hurt performance** badly.
    


---

### 2.5 What happens during a GC for Gen 0 (simplified)?

For a Gen 0 collection:

1. GC pauses managed threads (briefly) – a “stop the world” pause.
    
2. It finds all **live objects** in Gen 0 by following references from roots.
    
3. It marks dead objects.
    
4. It **compacts** the alive objects together (for some heaps) and updates references.
    
5. Memory of dead objects is freed.
    

For higher generations, similar but more expensive.

You don’t need to know all this detail, just the idea:

- Mark live objects
    
- Reclaim the rest
    
- Compact if needed
    

---

### 2.6 Why GC doesn’t handle everything: unmanaged resources

The GC:

- Only knows about **managed memory** (heap objects).
    
- It does **not know** how to:
    
    - Close a file handle
        
    - Release a socket
        
    - Close a DB connection
        
    - Free native memory allocated outside the CLR
        
## ⚖️ Conclusion

|**Statement**|**Role in GC**|**Validity**|
|---|---|---|
|**"GC passes from one gen to another if freeing the current gen wasn't enough for the request memory."**|Describes the **Trigger Mechanism.** If the Young Gen GC can't free enough space, the _survivors_ are promoted, contributing to the filling of the next gen. If the next gen is then full, a Major GC is triggered. This accurately describes the flow.|**Correct.**|
|**"No, it's about frequency, next gens are less frequently freed."**|Describes the **Design Goal/Philosophy.** The primary reason the system exists is to collect young objects frequently and old objects infrequently, which is the whole optimization.|**Correct.**|

That’s where **unmanaged resources** and `IDisposable` come in (next section).
---

### 3️⃣ Unmanaged Resources & Managed Wrappers

 Simple mental model

Take `FileStream fs = new FileStream("data.txt", FileMode.Open);`

What happens?

- `FileStream` object is allocated on the **managed heap** → GC can collect it.
    
- Inside `FileStream`, there’s a **file handle** allocated by the OS (unmanaged).
    

If you don’t close/dispose it:

- The OS keeps the file handle open
    
- You may hit “too many open files” or file locks
    
- Even if the .NET object is garbage-collected later, it might be **too late** or **not deterministic**
    

So you should:

`using (var fs = new FileStream("data.txt", FileMode.Open)) {     // use the file } // fs.Dispose() is called here automatically`

That `Dispose()` will:

- Close the OS file handle
    
- Release any OS resources early and deterministically
---

### 4️⃣ Finalizers, IDisposable & `using`

- Finalizer (`~MyClass`) – what it is, when it runs, why it’s not enough.
- A **finalizer** is a special method that the GC calls **before** an object is collected.
- - It’s **non-deterministic** (you don’t know _when_ it will run).
- Objects with finalizers are **more expensive** for GC (they go through a special queue).
    
- `IDisposable` pattern – when and why you implement it.
- Rule of thumb:
> If your class **creates** and **owns** a disposable, it should usually be disposable too.
    
- `using` / `await using` – how it works under the hood.
    
- Standard pattern: _“managed vs unmanaged fields inside a disposable type”_.
    
- `SafeHandle` and why it’s preferred to raw IntPtr in advanced cases.
    

---

## 2️⃣ When should you use `IAsyncDisposable`?

Use `IAsyncDisposable` when cleanup **naturally requires async operations**, e.g.:

- Your type owns an object that has `DisposeAsync()` (e.g. `DbContext` in EF Core, some streams, channels, etc.)
    
- You need to:
    
    - `await` an async flush/close
        
    - `await` a network call during cleanup
        

You **don’t** use it just because your class _does_ async stuff in general.

Rule of thumb:

> If `Dispose` needs to call async APIs to correctly release resources, implement `IAsyncDisposable`.

```c#
await using (var res = new MyAsyncResource())
{
    // ...
}

```
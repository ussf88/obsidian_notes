

## The Stack vs. The Heap: Core Concepts

Both the Stack and the Heap are simply regions of your system's **RAM** (Virtual Memory assigned by the OS) set aside for your running process.

- There is no special hardware chip for "the stack" vs "the heap." To the CPU, it’s all memory addresses in RAM.
    
- The difference between them is purely **how .NET organizes and manages those memory addresses**.
    

## 1. The Stack & Stack Frames

Even in a rich, high-level OOP language like C#, runtime execution boils down to **functions calling functions** and creating stack frames.

- **Definition:** The Stack is a dedicated region of memory where method calls are pushed and popped as the method returns.
    
- **Stack Frames:** Every method gets a sub-region (a stack frame) that holds its arguments and any locally declared value types. This frame is pushed on top of the stack.
    
- **Performance (The `rsp` register):** When a function is called, a CPU-level register (`rsp`), used to track the top of the stack, is pushed down by the exact size required by the method (which is known beforehand). When the function finishes, that pointer goes back to its original place. Allocating and deallocating takes a single instruction—zero background garbage collection lag.
    

### What Else Uses Stack Frames?

In C# and .NET, the following are treated as standard methods and get their own stack frames (unless optimized/inlined by the JIT compiler):

- **Properties (Getters & Setters):** Syntactical sugar. `p.Age` translates to `p.get_Age()`.
    
- **Constructors (`new Car()`):** Special functions named `.ctor` at the CIL level.
    
- **Operators (`+`, `-`, `==`):** When you write `a + b` for custom types, the compiler calls `operator +(a, b)`. Even primitive types evaluate through operator instruction calls.
    

## 2. Passing Arguments (`ref`, `out`, `in`)

A function call **always creates a copy** of the argument passed:

- **Value Types:** The copy is the actual data value.
    
- **Reference Types:** The copy is the memory address (pointer) pointing to the object on the Heap.
    

Because of this, if you change a property on a passed reference type, the original object changes. But if you assign a _brand new address/object_ to that argument, the original object passed by the caller does not change:

```c#
void ReplaceUser(User u)
{
    // Pointing local copy 'u' to a brand new memory location on the Heap
    u = new User { Name = "Charlie" }; 
}

// Calling side:
User myUser = new User { Name = "Alice" };
ReplaceUser(myUser);

Console.WriteLine(myUser.Name); // Still outputs "Alice"!
```

### The Exceptions: `ref`, `out`, and `in`

- They **do not** copy the address or the value. They make the argument point to the exact same memory address as the caller's variable.
    
- Any operation you do on the argument is exactly like doing it directly on the caller's variable.
    
- Typically used with value types, but can be used with reference types to overcome the issue in the code above (e.g., when a method needs to assign a totally new object to the caller's variable).
    

## 3. Reference Types vs. Value Types on the Stack

For reference types (like `string` or custom `class` instances):

- The actual object data lives on the **Heap**.
    
- The **memory address (pointer)** pointing to that object lives on the **Stack**.
    

### Threading & Stack Isolation

**The Stack is PER-THREAD.**

- Every time a thread is created, the OS allocates a brand new stack dedicated **only to that specific thread** (usually ~1 MB by default).
    
- If your application has 10 threads running concurrently, you have **10 separate stacks**. Thread A cannot read or write to Thread B’s stack frames.
    
- **Thread Safety:** Local value-type variables inside a method are thread-safe by default because they live on that thread’s private stack. Reference types are copied onto the stack frame as well, but since they are addresses, all threads reference the _same_ Heap object.
    
- **The `Interlocked` Rule:** If you pass reference types across threads, you must guard them. For example, incrementing an integer that is a field inside a class instance requires `Interlocked` or a `lock`, because that integer lives on the shared **Heap**.
    

### The Golden Rule of C# Memory

$$\text{Stack Allocation} \iff \text{Known Fixed Size at Compile Time}$$

$$\text{Heap Allocation} \iff \text{Dynamic / Variable Size at Runtime}$$

_(.NET can allocate a stack frame instantly because value types and reference pointers both have fixed, known sizes.)_

## 4. Structs (Value Types)

How do structs behave in this context?

- **Where they live:** "Value types live where they are declared." If a struct is a local variable, it lives on the Stack. If it is passed as an argument, a fresh copy of its value is made.
    
- **Struct Fields:**
    
    - If the struct contains value types, they live with the struct.
        
    - If the struct contains reference types, only the _address pointer_ lives with the struct. Because addresses are a fixed size, .NET knows the total size of the struct beforehand and can store it on the Stack.
        
- **Copy Semantics:** When a struct is passed, value-type fields are fully copied, but reference-type fields just copy the address. Therefore, the new struct points to the _same_ reference objects.
    
- **Class Fields:** Anything declared as a field inside a `class` lives with that class on the Heap. Even if it's a value type (like an `int` or a `struct`), it is stored inside that single memory allocation "box" on the Heap.
- if it's a ref type inside a class , only the adress get stored with the class , the catual ref object gets stored somewhere else in the heap , ref types are never stored inside their conating entity
    

```c#
User u = new User { Name = "Youssef", Age = 10 };  //class
UserS us = new UserS { Name = "Youssef", Age = 10 };  //struct

ChangeUser(u);  
ChangeUserS(us);  

Print(u);  
Print(us);  
  
void Print(Object b) => Console.WriteLine(JsonSerializer.Serialize(b));  
// Output for Class:  {"Name":"Youssef","Age":12,"courses":["Maths"]} -> Everything changed
// Output for Struct: {"Name":"Youssef","Age":10,"courses":["Maths"]} -> Only ref type changed

void ChangeUser(User u)  
{  
    u.Age = 12;  
    u.courses.Add("Maths");  
}  
void ChangeUserS(UserS u)  
{  
    u.Age = 12;  
    u.courses.Add("Maths");  
}  
```

> **Microsoft's Rule of Thumb for Structs:**
> 
> "Structs should almost always be immutable (read-only) and contain only simple value types."
> 
> If a struct needs to reference classes or mutate over time, it should probably be a `class`.

## 5. Arrays

We know that Value Type $\implies$ Fixed Size. But is the opposite true? Is Fixed Size $\implies$ Value Type?

- **No.** While all value types must have a fixed size, **not everything with a fixed size is a Value Type.** Even if a `class` consists entirely of primitive value types (like two 4-byte `int`s), C# forces it onto the Heap.
    
- **Arrays are Reference Types:** They live on the Heap.
    
- **Why?** Arrays are dynamic at runtime. When you declare `int[] numbers = new int[count];`, the size is unknown at compile time, which forces Heap allocation.
    

## 6. Strings

Strings are **100% Reference Types**. They live on the Heap, and when you pass a string to a method, you are passing an 8-byte memory address on the Stack.

However, C# tricks you into feeling like they are value types for two major reasons:

### A. Immutability

Once a string is created on the Heap, it can **never** be changed.

- If you try to "modify" a string, C# actually builds a brand-new string on the Heap and updates your stack pointer to point to the new one.
    
- When passed to a method, it acts like a value type because any modifications create a new string, leaving the caller's original string untouched.
    

```c"
string name = "Bat";
name = name + "man"; 
// On the surface, it looks modified.
// In reality, 3 strings live on the heap: "Bat", "man", and "Batman".
```

_(Note: To avoid heavy allocations during continuous string manipulation, use `StringBuilder`. It wraps a standard `char[]` under the hood and only reallocates if the array capacity is exceeded)._

### B. Operator Overloading (`==`)

If strings are reference types, `a == b` should theoretically check for matching memory addresses.

- Microsoft overloaded `==` for strings to intercept the call and compare the actual characters, hiding the pointer math.
    
- To actually check for reference equality, use `ReferenceEquals(a, b)`.
    

### The Intern Pool

Because strings are immutable, the CLR uses a memory-saving trick called the **Intern Pool**:

- It is a hidden, application-wide Hash Table.
    
- **Key:** The hash of the string content.
    
- **Value:** The memory address of the string on the Heap.
    
- A string content can only exist _once_ in the Intern Pool.
    

**How strings are interned:**

1. **Automatically:** Any string literal directly in your compiled code (e.g., `"hello"`, `"21"`).
    
2. **Manually:** Calling `string.Intern(s)` at runtime (use with caution).
    

Interned strings live for the lifetime of the application and bypass normal Garbage Collection. Strings built dynamically at runtime (via concatenation, `StringBuilder`, `ReadLine()`, etc.) are **not** automatically interned. They are ordinary Heap objects, even if their text matches an interned string.

```c#
string a = "hello"; 
string b = "hello"; // Points to the same object as 'a' (literal interned at compile time)
Console.WriteLine(a == b); // True
Console.WriteLine(ReferenceEquals(a, b)); // True!

string c = "hel"; 
string d = "lo"; 
string e = c + d; // "hello", but built dynamically at runtime
Console.WriteLine(e == a); // True (Value match)
Console.WriteLine(ReferenceEquals(e, a)); // False! (Different heap objects)
```

**How the CLR handles literals before runtime:**

When the CLR loads an assembly, it scans for string literals before the code even runs.

- _Check:_ Does the pool have an entry for this exact content?
    
- _If yes:_ The literal's reference in the compiled code is wired to the existing pooled object.
    
- _If no:_ A new string is allocated on the Heap, added to the pool, and wired to the reference.
    
    _(This is why two `"hello"` literals in entirely different classes end up sharing the exact same memory address)._

```c#
var str = "Hello ";  
AppendWorld(str);  
Console.WriteLine(str);  //prints Hello
void AppendWorld(string str) => str+=" World";
```
- ```mermaid
graph LR
    subgraph STACK ["STACK"]
        direction TB
        Frame2["AppendWorld Frame<br/>str : Address B"]
        ~~~
        Frame1["Main Frame<br/>str : Address A"]
    end

    subgraph HEAP ["HEAP"]
        direction TB
        ObjA(("Address A:<br/>'Hello '"))
        ObjB(("Address B:<br/>'Hello  World'"))
    end

    Frame2 --> ObjB
    Frame1 --> ObjA
```

```c#
var str = new Stringer() { value = "Hello " };  
AppendWorld(str);  
Console.WriteLine(str);  
void AppendWorld(Stringer str) => str.value+=" World";  // prints Hello World
  
class Stringer  
{  
    public string value { get; set; }  
  
    public override string ToString()  
    {        return value;  
    }}
```
- ```mermaid
graph LR
    subgraph STACK ["STACK"]
        direction TB
        Frame2["AppendWorld Frame<br/>str : Address A"]
        ~~~
        Frame1["Main Frame<br/>str : Address A"]
    end

    subgraph HEAP ["HEAP"]
        direction TB
        ObjA["Address A (Stringer)<br/>value : Address B"]
        ObjC(("Address C:<br/>'Hello '"))
        ObjB(("Address B:<br/>'Hello  World'"))
    end

    Frame2 --> ObjA
    Frame1 --> ObjA
    ObjA -->|"Updated pointer"| ObjB
    ObjA -.-|"Original (Unreferenced)"| ObjC
```
# 7 - Boxing vs Unboxing
- Boxing converts a **Value Type** (e.g., `int`, `struct`, `bool`) into a **Reference Type** (e.g., `object` or an interface).
- **What happens behind the scenes:**
    1. Memory is allocated on the managed **Heap** to store the value type plus object metadata (like type handles).
    2. The value is copied from the **Stack** into that new heap allocation.
    3. A reference (pointer) to the heap memory is returned.
- **Code:**

- ```c#
    int num = 42;         // Allocated on the Stack
    object obj = num;     // BOXING: 'num' is copied into a box on the Heap
```
    

#### 2. Unboxing (Heap $\rightarrow$ Stack)
- Unboxing extracts the value type out of the reference type back into a raw value.
#### Generics
- Before C# 2.0 (2005), **generics did not exist**. To build dynamic collections like lists, stacks, or hashtables without writing a separate class for every data type (`IntList`, `StringList`, `CustomerList`), language designers relied on object inheritance: **`System.Object`** is the root base class of everything in .NET.
- An `ArrayList` simply held an array of `object` references (`object[]`). Since every type inherits from `object`, a single `ArrayList` could store integers, strings, or custom classes interchangeably.
- Generics solved both issues by making type parameters explicit (e.g., `List<T>`). Regarding code generation: **C# does generate specialized versions of the code, but the Common Language Runtime (CLR) handles it at runtime (JIT phase), not the C# compiler.**
- ```
IL Code (List<T>) 
   │
   ├── JIT compiles List<int>    ──► Dedicated machine code (stores raw 32-bit-integers directly)
   ├── JIT compiles List<double> ──► Dedicated machine code (stores raw 64-bit- floats directly)
   └── JIT compiles List<string> ──┐
   └── JIT compiles List<Person> ──┴─► Shared machine code (all reference types-   share 64-bit pointers)
```

- **Value Types (`List<int>`, `List<DateTime>`):** The CLR creates a **specialized native**
- The CLR reuses generated types across the entire lifetime of an application process.
- It does not duplicate machine code or metadata once a closed generic type like `List<int>` has been compiled.

# 7- Le Heap
## 7.1 **The Managed Heap & Garbage Collector**
- managed memory is memeory managed by the GC , it frees it when no longer in use 
- unamanged memeory is memeory created through method that allocate directly on the heap and return a pointer , usually don't use it that much in c# , that memeory needs to be freed manually 
- ```c#
	IntPtr ptr = Marshal.AllocHGlobal(100);
	// Allocate 100 bytes of unmanaged memory.
	// You are responsible for freeing it.
	Marshal.FreeHGlobal(ptr);
  ```
- The **managed heap** is an area of memory used by the .NET runtime to store managed objects.when  you do  `Person p = new Person();` an object is allocated on the heap and the variable p stores a refrence to it ( p could be in stack or heap),the object lives independently of the variable that references it
- why do we need a GC , imagine 
```c#
	void Process()
	{
	    Person p = new Person();
	    p.Name = "John";
	}
```
when process finishes the vriabale p is reclmaid but not the memory allocated for the person object on the heap 
- how does the GC do it ? 
	- For ordinary compacting collections, you can think of the GC process in three steps: 
		- **Step 1 — Mark** The GC starts from its roots, follows references, and identifies reachable objects.Objects that aren't reachable are considered garbage.
		- **Step 2 — Relocate**The GC determines where surviving objects should move and updates the references that point to them.
		- **Step 3 — Compact** Surviving objects are moved together, eliminating gaps so the space can be reused.
	- some phases of garbage collection require managed threads to pause.This is often called a **GC pause** or _stop-the-world pause_.However, modern .NET supports background garbage collection, meaning some GC work can happen concurrently with your application.
	- what typically tiggers a GC :
	- ![[Pasted image 20261122191323.png]]
	- Can the GC collect circular references?
	- ```c#
class Person{public Address Address { get; set; }}
class Address{public Person Owner { get; set; }}
Person p = new Person();
Address a = new Address();

p.Address = a;
a.Owner = p;

p = null;
a = null;
		```  
	 - even tho they both refrecing each other , if none of them is rechable from a GC root they both get reclmaied , GC doesn't look at how many refrences you got but if you're rechable ![[Pasted image 20261122191517.png]]

## 7.2 **GC Generations, SOH & LOH**
**Imagine an ASP.NET Core application with 500,000 objects in memory. Should the GC examine all 500,000 objects every time it needs to reclaim some memory?**

That would be inefficient.

.NET solves this problem using **generational garbage collection**.
The .NET Garbage Collector is based on an observation called the _generational hypothesis_:

> Most objects die young. Objects that have already survived for some time are more likely to remain alive.

3 main Gneration Regions 
- 1 SOH :  **Small Object Heap** , where most ordinary managed objects are allocated.
	- this is the most accsessed and easiest and it has 3 Generations :
		- ![[Pasted image 20261122193401.png]]
		- **GEN 0** Most ordinary small objects are initially allocated in **Gen 0**,collected frequently,If an object is unreachable during a Gen 0 collection, its memory can be reclaimed.If it survives, it is normally promoted to Gen 1.
		- **GEN 1** :  acts as a buffer between short-lived and long-lived objects.These objects have survived at least one Gen 0 collection.If they survive a Gen 1 collection, they are normally promoted to Gen 2.
		- **GEN 2** :contains objects that have survived longer.like Singletons,application caches,configuration objects, Gen 2 objects remain in Gen 2 until they become unreachable and are eventually reclaimed.
	- When we say _"Gen 1 collection"_, we don't mean the GC collects only Gen 1.It collects **Gen 1 and every younger generation**.
		- ![[Pasted image 20261122194035.png]]

- 2 LOH : Large Object Heap :
	- when processing large data ( by default bigger than threshohold of 85kbytes for an "object") , these objects are directly put on the LOH , no GEN 0
	- Large objects are generally **collected during Gen 2**
	- ![[Pasted image 20261122194236.png]]
- 3 POH : pinned object Heap 
	- Sometimes .NET needs an object's memory address to remain stable.
	- Normally, the GC is allowed to move managed objects during compaction. But a **pinned object** cannot be moved while it is pinned.
	- The Pinned Object Heap (POH) is a special area for certain explicitly allocated pinned objects.
- Next Gen GC is often triggered when an allocation requirement isn't satisified by current Gen GC or if next GEN1 has so many survivros now 
- calling System.GC.Collect wakes up the GC // by default gen 2 collect
- collection gen 0 more frequent than gen 1 wihci is more frequent than gen 2
# 8 - Casting
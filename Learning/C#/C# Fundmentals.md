# CLR
- ![[Pasted image 20261214221056.png]]
- A Common Language Runtime (CLR) provides essential runtime services such as automatic memory management and exception handling. (The word “common” refers to the fact that the same runtime can be shared by other managed program ming languages, such as F#, Visual Basic, and Managed C++.) C# is called a managed language because it compiles source code into managed code, which is represented in Intermediate Language (IL). The CLR converts the IL into the native code of the machine, such as X64 or X86, usually just prior to execution. This is referred to as Just-in-Time (JIT) compilation.
- Base Class Library A CLR always ships with a set of assemblies called a Base Class Library (BCL). A BCL provides core functionality to programmers, such as collections, input/out put, text processing, XML/JSON handling, networking, encryption, interop, con currency, and parallel programming
- Runtime = CLR+BCL + Application layer(for web or desktop...)
- static class = all memebrs are static can't be instatited 
- The predefined Numeric  types in C# are as follows:
	- Signed integer (sbyte, short, int, long)
	- Unsigned integer (byte, ushort, uint, ulong) 
	- Real number (float, double, decimal) 
	- ![[Pasted image 20261214225414.png]]
	- Integral type conversions are implicit when the destination type can represent every possible value of the source type. Otherwise, an explicit conversion is required;
	- integral type / integral type always = integral type ( remiander elminitaed)
	- Overflow :
		- At runtime, arithmetic operations on integral types can overflow. By default, this happens silently—no exception is thrown, and the result exhibits “wraparound” behavior
		- The checked operator instructs the runtime to generate an OverflowException rather than overflowing silently when an integral-type expression or statement exceeds the arithmetic limits of that type. The checked operator affects expressions with the ++, −−, +, − (binary and unary), *, /, and explicit conversion operators between integral types
		- ![[Pasted image 20261214232439.png]]
	- Decimal 
		- decimal is useful for financial computations and values that are “human-made"
		- ![[Pasted image 20261214232821.png]]
- Indices 
	- Indices let you refer to elements relative to the end of an array, with the ^ operator. ^1 refers to the last element, ^2 refers to the second-to-last element
- Ranges : let you “slice” an array by using the .. operator
	-  [..i] => untill indice i exlusive
	- [i..] => starting indice i inclusive
	- [i..j] => froim indice i inclusive to indice j exlucisve
- Arrays 
	- Rectangular : n by m matrix int [ , ] arr = new int [a , b];
	- jagged Arrays : an array of arrays , can have different sizes each row 
- Null operators :
	- var t = a ?? b; => var t = a!=null ? a : b;
	- var t  ??= a; => if(t is not null) t= a; => t = t ?? a;
- expresions : lines of code that return a value 
- modifiers 
	- access modifiers : 
		- internal : wihtin same assembly 
		- protected : class and subclasses 
		- protected internal : protected union internal 
		- private protected : internal intersect protected 
	- inheritence 
		- new : hiding happens whenever a derived class declares a member (field, method, property, etc.) with the **same name** as a member in a base class, **without** overriding it
		- override : ovverides a virtual method, shoudl be used also when implemting an abstract method in an abstract clas s, interfaces don't use it tho when impelting their memebrs
		- sealed ovveride : same as ovveride but end the chain of polymorphism
		- virtual: declare a new overradable method 
	- readonly : field can only be set at declaration or inside constrctor and can't be reaasigned later 
	- const : the value has to be determined at compile time 
	- volatile 
- Runtime vs Compiletime type :
	- Base c = new Derived();
	- 1- the object on the heap is of type Derived , the pointer see it from a Base type
	- 2- compile time type is Base , Runtime type is Derived
	- 3- therefore you can't call any memebrs that's not defined in Base (even if defined on dervied) in the code because it's compile time , you tho using reflections call it cause it resolves at runtime
	- 4- polymorphism with vairtual and oveeride will call Dervied type methods and props
	- hiding will call base type methods and props
	- this doesn't apply to field all of them are accseed from the base type 
- Method signature is comprimised from :
	- method name
	- number of params and their type
	- generic type
	- order of params
	- ref out in 
- unmodifiable properties:
	- public int a {get;} => no set , not assignable at all outside type , assignable inside ctor
	- public int a {get; private set;} => private set , can only be set inside class anywhere inside it but not outside
	- public int a {get; init } => init , can only be set during ctor or object intizilaition afterwards become readonly, can add a required modifer to make it required 
- indexers : 
	- ![[Pasted image 20261215215923.png]]
- static ctor : called once per type when the first instance of it is ccreated , used to intilize static memebers
- static class : only static memebers , can't be isnatcited nor subclassed
- Finalizers are class-only methods that execute before the garbage collector reclaims the memory for an unreferenced object. The syntax for a finalizer is the name of the class prefixed with the ~ symbol: ~MyClass() { ..}
- Downcast : to cast an object from base class to subclass
	- explciit : Sub a =(Sub) d; ( can throw if  d not siutable type)
	- as : evalutes to null if downcast doesn't succsed instead of throwing Sub a = d as Sub;
	- is : returns a bool to say if the cast will succsed , can also store the down cast result in a vairblae : if (d is Sub a) {...}
- inheritance and function call :
	- overloaded method with type like Base type and child type will use the most speicific type but taht's resolved **at compile time** aka
	- 
	  ```c#
	  static void Foo (Asset a) { } 
	  static void Foo (House h) { }
	  House h = new House (...); 
	  Foo(h); // Calls Foo(House)
	  Asset a = new House (...); 
	  Foo(a); // Calls Foo(Asset)
	  ```
  - struct 
	  - are value type and don't support inheritance
	  - readonly struct enforce all fields to be read only
	  - a ref struct is a struct that can never live on the heap , only on stack , this is acheived through prohibintg you from placing it in the heap , so no array of ref structs no ref struct as part of a class tec

  - An interface is similar to a class, but only specifies behavior and does not hold state (data)
	  -  different from an abstract class by 
		  - supporting multi implemantation
		  - can't have instance fields ( can have static fields tho lol)
		  - can't have constrctors
	  - an **implemenetd** interface memebr is by default sealed , must be marked virtual to be ovverridden 
	  - default members  :
		  - adds a default implementation to an interface member, making it optional to implement
		  - to call a default member that's not implemented on a class you need to have the refence be of type of that interface 
  - Enums : 
	  - value type that give you a selected range of values
	  - a cominbale enum is an enum where a value can be a combination od defined values 
	  - to use it we do [Flags] enum BorderSides { None=0, Left=1, Right=2, Top=4, Bottom=8 }
	  - BorderSides leftRight = BorderSides.Left | BorderSides.Right;
	  -  use bitwise operators such as | and &.
	  - if (leftRight.HasFlag(BorderSides.Left)) // HasFalg is defined
- Generics
	- Constraints :
	- ![[Pasted image 20261216004139.png]]
	- when you want to cast a Gneric type variable to a known type use as 
- Covariance :
	- going from specific to generic 
	- `IEnumerable<Aniaml> = IEnumerable<Dog>`
	- 
  - If Dog inherits from Animal => `X<Dog>` can be converted to `X<Animal>` :
    - ways of converting are for example :
      - taking `X<Dog>` as an argument for a method waiting for `X<Animal>`
      - `X<Animal> x = xDog;`
	  - only works when the type only produces T
	- `out` keyword allows you to declare a covariant generic type and use the above features
	- Only apply to Interfaces and Delegates not classes
  - Contravariance :
    - from Generic to specific
    - `Action<Dog> = Action<Animal>`
    - If Dog inherits from Animal => `X<Animal>` can be converted to `X<Dog>` :
    - ways of converting are for example :
      - taking `X<Animal>` as an argument for a method waiting for `X<Dog>`
      - `X<Dog> x = xAnimal;`
      - only works when the type only consumes T
    - `in` keyword allows you to declare a contravariant generic type and use the above features
	- Only apply to Interfaces and Delegates not classes
- Invariant type consume and produce T like IList
- Delegates :
	- A delegate is an object that knows how to call a method
	- A delegate type defines the kind of method that delegate instances can call
	- ![[Pasted image 20261216132000.png]]
	- delegate declares the type , using that type we can create instances
	- Multicast Delegates All delegate instances have multicast capability. This means that a delegate instance can reference not just a single target method but also a list of target methods
		- ![[Pasted image 20261216132633.png]]
		- in the exmaple above , it's not a recrusive call where each method takes the result of the previous , it's mutiple method executing sequently and we only get the reuslt of the last , we prefer void methods in this case, all calls get the same inputs from the original ivoke since they're the same signature
		- The - and -= operators remove the right delegate operand from the left delegate operand: d -= SomeMethod1;
		- ![[Pasted image 20261216135608.png]]
		- Func and Action are predefined delegate types 
- Events
	- ```c#
var stock = new Stock();
var s = new Subscriber();

stock.CountChanged += s.CountChangedHandler;

stock.Count = 12;
stock.Count++;

class CountChangedEventArgs : EventArgs
{
    public int Count { get; }

    public CountChangedEventArgs(int count) => Count = count;
}

class Subscriber
{
    public void CountChangedHandler(object? sender, CountChangedEventArgs e)
    {
        Console.WriteLine($"Received count {e.Count}");
    }
}

class Stock
{
    public event EventHandler<CountChangedEventArgs>? CountChanged;

    private int _count;
    public int Count
    {
        get => _count;
        set
        {
            _count = value;
            OnCountChanged(new CountChangedEventArgs(value));
        }
    }

    protected virtual void OnCountChanged(CountChangedEventArgs e)
    {
        CountChanged?.Invoke(this, e);
    }
}
	  ```
	  - for event pattern we use 
	  - event keyword to control only += and -= from outside
	  - eventhanlder<> as the type of the broadcastring delegate ( and the susbribers delegate)
	  - add a virtual On{Event} that calls the event 
	  - inherit from EventArgs to pass the payload
  - lambda expression :
	  - a lamnda that captures an outer var is called a closure 
	  - Captured variables are evaluated when the delegate is actually invoked, not when the variables were captured
  - Enumeration 
	  - Enumerator is a cursor **object** that's let you go fowrard into the elemnts , it has a Current filed and a bool MoveNext() to move the cursor , whne you reach the end it returns false
	  - en Enumerable is a class that has a method called GetEnumeartor that return an Enumerator that you can use to enumrate the values in that Enumerable 
	  - ![[Pasted image 20261216152603.png]]
	  - an iterator is a method that use yield return and can be used to generate an IEnumerable
		  - each time you use yield return a value is returned and the stateb is preserved , next call the executon resume from the next line 
		  - yield break end the method 
	  - ![[Pasted image 20261216213108.png]]
- Nullable Value types :
	- in value types to represtn nonexistant value we can switch to using nullable type and get access to null 
	- T? => Nullable`<T>` which is a lghtweight strcut with 2 imporant memebers , Value and HasValue bool  
- Nullable Refrence Types : 
	- Whereas nullable value types bring nullability to value types, nullable reference types do the opposite. When enabled, they bring (a degree of) non-nullability to reference types, with the purpose of helping to avoid NullReferenceExceptions
	- After being enabled, the compiler makes non-nullability the default: if you want a reference type to accept nulls without the compiler generating a warning, you must apply the ? suffix to indicate a nullable reference type
- Records :A record is a special kind of class or struct that’s designed to work well with immut able (read-only) data.
	- also useful in creating types that just combine or hold data
	- by default a record is a class , to make it a struct use record struct MyRecord {}
	- record overloads euqality functions to have equality based on fields
	- ![[Pasted image 20261216160213.png]]
	- non destrctive mutation 
		- Point p1 = new Point (3, 3); Point p2 = p1 with { Y = 4 };
- Patterns :
	- ![[Pasted image 20261216160851.png]]
	- ![[Pasted image 20261216161053.png]]
	- ![[Pasted image 20261216161107.png]]
- Attributes :
	- An attribute is defined by a class that inherits (directly or indirectly) from the abstract class System.Attribute.
	- `[AnAttribute]` 
	- they can have paramters like `[Route(...)]`
- Char helpful methods :
	- ![[Pasted image 20261216162736.png]]
- String helpful methods :
	- StringComparison.InvariantCultureIgnoreCase
	- IndexOf is more powerful: it returns the first position of a given character or substring (or −1 if the substring isn’t found)
	- StartsWith
	- EndsWith
- Querables :
	- Instead of executing a C# lambda in memory, `Queryable.Where(...)` builds an **Expression Tree**—a data structure representing _what_ the code means (like `x => x.Age > 18` as a tree of nodes), not compiled IL code.
	- Then the LINQ provider (like Entity Framework) reads that tree at runtime and translates it into a SQL `WHERE Age > 18` query so the **database** filters the rows instead of pulling the whole table into memory first.
	- Linq method have 2 defitions , one local for ineumrable that takes delegates and one for queryable that takes epxression trees
- Linq Methods:
	- `SelectMany` flattens only **one** level of nesting per call, it takes a selector tat for each elemnt yields a collection , that collection is falletend with the rest into one single collection 
	- Join 
		- ![[Pasted image 20261216225628.png]]
		- GroupJoin : left join with grouping for left record {right matchign records}
	- GroupBy ; returns a list of gorupings , a grouping is a collection that you can enumrate and use linq on that also has a peorperyt key 
		- ![[Pasted image 20261216230613.png]]

# Unmanaged resources 
- **Unmanaged** means it lives _outside_ the GC's world, so the GC doesn't know it exists and will never clean it up for you. Strictly speaking, these are called unmanaged **resources**
- ### What kinds of resources?
	- **Operating system handles:** files, sockets, pipes, threads, window handles
	- **Database connections** (a real connection held open on the server)
	- **Native memory:** memory allocated by C/C++ libraries, or by you via `Marshal.AllocHGlobal`
	- **GDI/graphics objects:** brushes, bitmaps in `System.Drawing`
	- **Anything from a native DLL** you call through P/Invoke
- C#’s using statement provides a syntactic shortcut for calling Dispose on objects that implement IDisposable, using a try/finally block
- ![[Pasted image 20261216232636.png]]
- ![[Pasted image 20261216232831.png]]
- ![[Pasted image 20261216233018.png]]
- ![[Pasted image 20261216233355.png]]
- when to use gc,filize again 
	- ![[Pasted image 20261216233931.png]]
	
	
	
# Threading
- A thread is an execution context that can proceed independently of others.
- Each thread runs within an operating system process
- MultiThreading is using mutiple threads in one process , irrelvant if they run sepeartly or in parallel
- Concurency is having tasks progress at the same time either by context switching or by having some sort of paralelsim 
- paralelsim is tasks running at exactly the same time , in paralel , it can come form multiple threads, multiple processes, SIMD, GPUs
- ![[Pasted image 20261217015429.png]]
- in the xampel above , thread creates a forgournd thread, so main thread continues running but process won't exit untill all forgorund threads finish , regardless if we have a join or no 
- ![[Pasted image 20261217021238.png]]
- ![[Pasted image 20261217015929.png]]
- ![[Pasted image 20261217021423.png]]
- The pool is only used when you go through pool APIs: `Task.Run`, `ThreadPool.QueueUserWorkItem`, `Parallel.For`, `async/await` continuations, timers.
- task.run => all threadpool resposbility  
- parralel.for => thread pool + current thrterad participates
- since Task.Run() runs on a different thread geenrally , it is multithreading , doesn't mean paralel or concurrent tho
- ## Tasks
- ![[Pasted image 20261217115357.png]]
- A **Task** is an easier, higher-level tool than a raw thread. ( it' multithreading btw)
	1. **It's an abstraction.** A task represents "some work in progress". It may run on a thread, or it may not need one at all (for example, while waiting for a network response).
	2. **You can chain tasks.** With continuations ("when this finishes, do that"), you can combine tasks without writing waiting logic by hand.
	3. **It's fast to start.** Tasks run on the thread pool, which reuses existing threads instead of creating a new one every time.
	4. isn't thread blocking on i/o bound 
- Tasks use pooled threads by default, which are background threads. This means that when the main thread ends, so do any tasks that you create
- You can obtain the result later by querying the Result property. If the task hasn’t yet finished, accessing this property will block the current thread until the task finishes
- ![[Pasted image 20261217120817.png]]
- ![[Pasted image 20261217121327.png]]
- ![[Pasted image 20261217122713.png]]
- **Synchrone :** l'appelant **attend** que l'opération soit terminée avant de continuer. Le code s'exécute ligne par ligne, et chaque ligne bloque la suivante.
- **Asynchrone :** l'appelant **lance** l'opération, puis **continue** son travail sans attendre. Le résultat est récupéré plus tard, quand l'opération se termine.
- `ValueTask<T>` is a **struct** version of `Task<T>`, designed to avoid allocating a task object when the result is often available immediately,Many async methods often finish synchronously, for example a cache hit
- ![[Pasted image 20261217125124.png]]
- Task.WhenAny returns a task that completes when any one of a set of tasks complete.
- Task.WhenAll returns a task that completes when all of the tasks that you pass to it complete.
- ![[Pasted image 20261217150951.png]]
- ## Synchronization 
- Synchronization is particularly important when multiple threads access the same data
- ![[Pasted image 20261217143825.png]]
- Exclusive 
	- lock ( refrence type private field usually an object){...} // only one thread at a time
- ![[Pasted image 20261217144831.png]]
- Non Exclusive : The nonexclusive locking constructs serve to limit concurrency. In this section, we cover semaphores and read/writer locks, and also illustrate how the SemaphoreSlim class can limit concurrency with asynchronous operations
	- ![[Pasted image 20261217150419.png]]
- if we have an expensive field that we only wanna intilize when it's requested ( and if ) for the first time , we could do something liek this ( with added thread safety)
	- ![[Pasted image 20261217151700.png]]
	- ``Lazy<T>`` give you that with Lazy _expensive = new Lazy (() => new Expensive(), true); true to singify thread safe 
- Interlock is a special class for common increment and crement that need to be thread safe , no need for  a lock
- ![[Pasted image 20261217152845.png]]
- ![[Pasted image 20261217152951.png]]
- to Handle an AggregateExcpetion , you check the innerexcpetions 
	- ![[Pasted image 20261217153222.png]]
- ![[Pasted image 20261217153521.png]]

# OOP
OOP principles : 
Encapsulation : 
	- hiding implementation through access modifiers  init , private set
	- binding data and behaviour through classes/strcuts etc
Abstraction :
		- **Cache la complexité d’utilisation**
	- Abstraction means showing **only the essential features** and hiding complex implementation details
	- - through iunterfaces and abstract classes
Inheritance : 
	- Reuse and extend existing classes to reusing code and extending or modifying behavior.
Polymorphism :
	- Polymorphism means “many forms.”  
	- The same method name can behave differently depending on the object that’s calling it.
	-  **Compile-time polymorphism** → _Method overloading_ (same name, different parameters)
	- Runtime polymorphism → _Method overriding_ (via inheritance + `virtual`/`override`)
	- interfaces
	- Generics

# Design Patterns
## Creational

### Singleton 
![[Pasted image 20261217205438.png]]
uses :
- **Logger:** one sink, one file handle.
- **Configuration / settings:** loaded once, read everywhere.
- **In-memory cache** shared across requests.
disadvantges :
- Hard to unit Test.
- scaling
- global state 

### Factory ( simple)
![[Pasted image 20261217210902.png]]

## Behavioral
### Strategy
Define a family of interchangeable algorithms, put each behind a common interface, and let the client choose which one to use
used to not violate Open/Closed principal
![[Pasted image 20261217204710.png]]

### Observer
One object (the **subject**, or publisher) keeps a list of other objects (the **observers**, or subscribers) and **notifies them automatically** when something happens. The subject doesn't know or care what the observers do with the notification.

It's a **one-to-many** relationship: one change, many reactions, with loose coupling.
- solves this issue
- ![[Pasted image 20261217211328.png]]
- in c# implemnetd with events 
- ![[Pasted image 20261217211347.png]]

## Strctural
### Decorator 
**Add behavior to an object by wrapping it** in another object that has the **same interface**
solves : using inheritance to extend behavior
how : by using mplemting and interfac and taking the object in compsition, 
![[Pasted image 20261217214520.png]]
### Adapter : 
like an adapater , adapt an interface that you can't use by wrapping it (compsotion) and implemting the interfcae you want 

### Repository
It separates **business logic** from **data access**.
Advatnges :
- Isolating the domain from the persistence technology.
- Making business logic **unit-testable**.
disadvantges:
	**A redundant layer over EF Core.** `DbContext` is already a repository and Unit of Work. Wrapping it adds classes and indirection with little gain, and many developers (and Microsoft's own docs, depending on context) question it for that reason.

# SOLID
- S: Single Responsibility Principle
- Open/Closed Principle :  Software entities should be **open for extension, closed for modification**
	- Siwtch on Paymenst
	- Fixed with startegy pattern 
- Liskov Substitution Principle : Objects of a subclass must be usable **anywhere the base class is expected**
	- example : Bird, Pneguin 
	- fix with interfaces Ifly
- Interface Segregation Principle : Clients shouldn't be forced to depend on methods **they don't use**. Prefer several small, specific interfaces over one fat one.
	- ![[Pasted image 20261217215931.png]]
- Dependency Inversion : High-level modules shouldn't depend on low-level modules. **Both should depend on abstractions.**
	- violation 
	- ![[Pasted image 20261217220322.png]]
	- OrderService ( bsuiness so high level) depeends on sql service ( low level detail)
	- fix : abstract the sql, email part , both should depend on that asbtraction
	- ![[Pasted image 20261217220612.png]]
- ### What IoC means

> Your code doesn't control the flow or the creation of things. **A framework or outside party does, and calls your code.**

# Additional 
## CQRS (rapidly)

**Command Query Responsibility Segregation**: use **separate models** for **writing** and **reading** data.
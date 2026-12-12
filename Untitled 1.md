A field stores data directly, while a property controls access to that data using get and set.
prop = field + getter et setter (control d'access)
Encapsulation means hiding internal data and exposing controlled access through methods or properties.

En .NET, un projet de type **Class Library** (traduit par **Bibliothèque de classes** en français) est un projet qui ne s'exécute pas tout seul. Contrairement à une application console ou une API web, il n'a pas de point d'entrée (pas de méthode `Main` ou de fichier `Program.cs`).

Son but unique est de **stocker du code réutilisable** (des classes, des interfaces, des fonctions) pour que d'autres projets puissent l'utiliser.

access modifiers
public  
private  
protected  
internal same project

Deferred Execution
var t1 = Enumerable.Range(0, 10).ToList();  
var t2 = t1.Where(e => e % 2 == 0); //linq => ienumerable => deffered execution  
// t2 stocke la logique et pas le valeur concréte  
t1.Add(12);  
t1.Add(14);  
t1.Add(13);  
//execution que lorsque on fait appel à tolist() , ou si on essaye d'accedr au elemnts

try  
{  
int result = 10 / 0;  
}  
catch (DivideByZeroException ex)  
{  
Console.WriteLine(ex.Message);  
}  
finally  
{  
Console.WriteLine("Always executed");  
}
how to throw exception : Throwing exception:
how to create custom exception 


nullable
Historically, in C#, reference types could always be `null`. and value types could never be null
This compiles because `!` tells the compiler: Trust me, I know what I’m doing.


async / await : code async vs code sync , Task 
A thread is what actually runs your code.
Synchronous code runs **line by line**, and each line must finish before the next one starts. =>Thread waits doing nothing
Asynchronous code allows the program to start an operation, then free the thread while waiting for the result. => for I/O operations
`await` pauses **your method**, not necessarily **the thread**.
This is called the **Thread Pool**.

A delegate is a type that represents a method. Func , Action
Lmabda expressions A lambda expression is a short way to define an anonymous function, often used with LINQ.
extension methods
Extension methods allow you to add methods to existing types.

-----

Records
Records are useful for immutable data models and DTOs.
The primary goal of a record is to provide **value-based equality** (two objects are equal if their properties hold the same values) and **immutability** (the data cannot change after it is created).


IDisposable and using , and GC



String vs StringBuilder

depedncy

named depdencies 
mocking in unit tests, start with a normal non moicking 

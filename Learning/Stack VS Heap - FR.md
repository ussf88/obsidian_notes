calen## Stack vs. Heap : les concepts essentiels

La Stack et le Heap sont deux zones de la **RAM** (mémoire virtuelle attribuée par l'OS) réservées à ton processus en cours d'exécution.

- Il n'existe pas de puce matérielle spéciale pour la Stack ou le Heap. Pour le CPU, ce sont simplement des adresses en RAM.
- La différence vient de **la façon dont .NET organise et gère ces adresses mémoire**.

## 1. La Stack et les Stack Frames

Même dans un langage OOP de haut niveau comme C#, l'exécution repose sur des **fonctions qui appellent d'autres fonctions** et créent des Stack Frames.

- **Définition :** La Stack est une zone mémoire où les appels de méthodes sont empilés, puis retirés quand les méthodes se terminent.
- **Stack Frames :** Chaque méthode possède une petite zone (Stack Frame) qui contient ses arguments et ses Value Types locaux. Cette Frame est ajoutée au sommet de la Stack.
- **Performance (registre `rsp`) :** Lorsqu'une fonction est appelée, le registre CPU `rsp`, qui indique le sommet de la Stack, est déplacé selon la taille nécessaire à la méthode (connue à l'avance). Quand la fonction se termine, le pointeur revient à sa position initiale. L'allocation et la libération sont très rapides, sans attendre le Garbage Collector.

### Qu'est-ce qui utilise aussi des Stack Frames ?

En C# et .NET, ces éléments fonctionnent comme des méthodes classiques et peuvent avoir leur propre Stack Frame (sauf si le compilateur JIT les optimise avec de l'inlining) :

- **Properties (Getters & Setters) :** C'est du sucre syntaxique. `p.Age` correspond à `p.get_Age()`.
- **Constructors (`new Car()`) :** Ce sont des fonctions spéciales appelées `.ctor` au niveau CIL.
- **Operators (`+`, `-`, `==`) :** Pour des types personnalisés, `a + b` peut appeler `operator +(a, b)`. Pour les types primitifs, des instructions dédiées peuvent être utilisées.

## 2. Passage d'arguments (`ref`, `out`, `in`)

Par défaut, un appel de fonction **crée une copie** de l'argument transmis :

- **Value Types :** On copie la valeur elle-même.
- **Reference Types :** On copie la référence (l'adresse mémoire) qui pointe vers l'objet dans le Heap.

Donc, si tu modifies une propriété de l'objet reçu, l'objet original change. Mais si tu attribues un **nouvel objet** au paramètre, la variable de l'appelant ne change pas :

```c#
void ReplaceUser(User u)
{
    // La copie locale 'u' pointe maintenant vers un nouvel objet dans le Heap
    u = new User { Name = "Charlie" };
}

// Côté appelant :
User myUser = new User { Name = "Alice" };
ReplaceUser(myUser);

Console.WriteLine(myUser.Name); // Affiche toujours "Alice" !
```

### Les exceptions : `ref`, `out` et `in`

- Ils permettent de passer la variable **par référence**, au lieu de copier sa valeur ou sa référence d'objet.
- Le paramètre donne accès à la variable de l'appelant. Attention : `in` ne permet pas de réassigner le paramètre, et `out` doit recevoir une valeur dans la méthode.
- Ils sont souvent utilisés avec les Value Types, mais fonctionnent aussi avec les Reference Types. Par exemple, `ref` permet à une méthode de remplacer l'objet référencé par la variable de l'appelant.
- **With `ref`:** You have a direct line to the caller's variable slot on the stack, allowing you to completely reassign what object the caller is pointing to.

## 3. Reference Types vs. Value Types dans la Stack

Pour les Reference Types (comme `string` ou les instances de `class`) :

- Les données de l'objet se trouvent dans le **Heap**.
- Une variable locale peut contenir, dans la **Stack**, une **référence (pointer)** vers cet objet.

### Threading et isolation de la Stack

**Chaque thread possède sa propre Stack.**

- Quand un thread est créé, l'OS lui réserve une Stack dédiée (sa taille par défaut dépend de la configuration et de la plateforme).
- Si ton application a 10 threads, elle a **10 Stacks séparées**. Chaque thread utilise ses propres Stack Frames.
- **Thread Safety :** Les variables locales qui ne sont pas partagées sont généralement indépendantes entre threads. En revanche, plusieurs threads peuvent avoir des références vers **le même objet dans le Heap**.
- **Règle `Interlocked` :** Si plusieurs threads modifient une même donnée partagée, il faut gérer la synchronisation. Par exemple, pour incrémenter un champ `int` partagé, on peut utiliser `Interlocked` ou un `lock`.
- pourquoi chaque thread à son stack , parceque les threads s'execute en // donc on peux pas avoir plusieurs thread avec des pointer sur le haut de stack diffeent , en gros le stack c'est pas thread safe 
### Règle pratique sur la mémoire en C#

$$\text{Stack Allocation} \iff \text{Taille fixe connue à l'avance (cas courant)}$$

$$\text{Heap Allocation} \iff \text{Objets et allocations gérés dynamiquement (cas courant)}$$

_À retenir : ces règles sont des simplifications. En .NET, l'emplacement réel dépend aussi du contexte et des optimisations JIT. Les références et les Value Types ont une taille connue, ce qui facilite la gestion des Stack Frames._

## 4. Structs (Value Types)

Comment fonctionnent les `struct` dans ce contexte ?

- **Où elles sont stockées :** Un Value Type est stocké directement dans son emplacement. Une `struct` locale peut être dans la Stack ; une `struct` qui est un champ de `class` se trouve dans l'objet du Heap. Lors d'un passage par valeur, son contenu est copié.
- **Struct Fields :**
  - Si la `struct` contient des Value Types, leurs valeurs sont stockées directement dans la `struct`.
  - Si elle contient des Reference Types, seules leurs **références** sont stockées dans la `struct`. Les objets référencés restent séparés dans le Heap.
- **Copy Semantics :** Quand on copie une `struct`, ses champs Value Types sont copiés par valeur. Pour ses champs Reference Types, seules les références sont copiées. Les deux `struct` peuvent donc pointer vers **les mêmes objets**.
- **Class Fields :** Les champs Value Types d'une `class` sont stockés directement dans l'objet de cette `class`, dans le Heap.
- Si une `class` contient un champ Reference Type, elle stocke seulement sa référence. L'objet référencé se trouve ailleurs dans le Heap.

```c#
User u = new User { Name = "Youssef", Age = 10 };  // class
UserS us = new UserS { Name = "Youssef", Age = 10 }; // struct

ChangeUser(u);
ChangeUserS(us);

Print(u);
Print(us);

void Print(Object b) => Console.WriteLine(JsonSerializer.Serialize(b));
// Résultat pour Class :  {"Name":"Youssef","Age":12,"courses":["Maths"]} -> Tout a changé
// Résultat pour Struct : {"Name":"Youssef","Age":10,"courses":["Maths"]} -> Seul l'objet référencé a changé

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

> **Conseil de Microsoft pour les Structs :**
>
> En général, une `struct` devrait être immutable (read-only) et contenir des données simples.
>
> Si elle doit référencer beaucoup d'objets ou changer fréquemment, une `class` peut être plus adaptée.

## 5. Arrays

On sait qu'un Value Type a une taille fixe. Mais est-ce que tout ce qui a une taille fixe est un Value Type ?

- **Non.** Un objet de `class` peut avoir des champs de taille fixe (par exemple deux `int`), mais reste un Reference Type qui est normalement alloué dans le Heap.
- **Les Arrays sont des Reference Types :** Elles sont normalement stockées dans le Heap.
- **Pourquoi ?** La longueur d'un Array peut être décidée au runtime. Avec `int[] numbers = new int[count];`, la taille dépend de `count`.

## 6. Strings

Les `string` sont des **Reference Types**. Leurs objets sont stockés dans le Heap. Quand tu passes une `string` à une méthode par valeur, tu copies sa référence (généralement 8 bytes dans un processus 64 bits).

Mais elles ressemblent parfois à des Value Types pour deux raisons :

### A. Immutability

Une fois créée, une `string` ne peut **plus être modifiée**.

- Si tu essaies de « modifier » une `string`, une nouvelle valeur `string` est produite et la variable peut ensuite pointer vers cette nouvelle valeur.
- Dans une méthode, réassigner le paramètre `string` ne modifie pas la variable de l'appelant.

```c#
string name = "Bat";
name = name + "man";
// On dirait que la string a été modifiée.
// En réalité, une nouvelle string "Batman" est créée.
```

_Conseil : pour éviter trop d'allocations quand tu construis de longues strings, utilise `StringBuilder`. Il utilise un buffer de caractères et peut l'agrandir si nécessaire._

### B. Operator Overloading (`==`)

Pour les `string`, `a == b` compare leur **contenu**, pas simplement leurs adresses mémoire.

- L'operator `==` de `string` a été défini pour comparer les caractères.
- Pour vérifier si deux références pointent vers le même objet, utilise `ReferenceEquals(a, b)`.

### L'Intern Pool

Comme les strings sont immutable, le CLR utilise un mécanisme appelé **Intern Pool** pour réutiliser certaines strings.

- C'est une table interne qui permet de retrouver des strings partagées.
- **Key :** Le contenu de la string sert à identifier la valeur recherchée.
- **Value :** Une référence vers la string dans le Heap.
- Pour un contenu donné, l'Intern Pool garde une seule instance interned.

**Comment les strings deviennent interned :**

1. **Automatiquement :** Les string literals présents dans le code compilé, comme `"hello"` et `"21"`.
2. **Manuellement :** En appelant `string.Intern(s)` au runtime (à utiliser avec prudence).

Les strings interned restent généralement accessibles pendant la durée de vie du processus. Les strings créées dynamiquement au runtime (concaténation, `StringBuilder`, `ReadLine()`, etc.) ne sont **pas automatiquement interned**. Elles restent des objets ordinaires dans le Heap, même si leur contenu correspond à une string interned.

```c#
string a = "hello";
string b = "hello"; // Même objet que 'a' grâce à l'Intern Pool
Console.WriteLine(a == b); // True
Console.WriteLine(ReferenceEquals(a, b)); // True !

string c = "hel";
string d = "lo";
string e = c + d; // "hello", construit dynamiquement au runtime
Console.WriteLine(e == a); // True (même contenu)
Console.WriteLine(ReferenceEquals(e, a)); // False ! (objets différents)
```

**Comment le CLR traite les string literals :**

Quand les strings littérales sont chargées, le runtime peut les associer aux objets partagés dans l'Intern Pool.

- _Vérification :_ Le pool contient-il déjà cette valeur exacte ?
- _Si oui :_ La référence du literal utilise l'objet déjà présent.
- _Si non :_ Une nouvelle string est créée dans le Heap et ajoutée au pool.

_C'est pour cela que deux literals `"hello"` dans des classes différentes peuvent partager le même objet._

```c#
var str = "Hello ";
AppendWorld(str);
Console.WriteLine(str); // Affiche Hello
void AppendWorld(string str) => str += " World";
```

```mermaid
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
void AppendWorld(Stringer str) => str.value += " World"; // Affiche Hello World

class Stringer
{
    public string value { get; set; }

    public override string ToString()
    {
        return value;
    }
}
```

```mermaid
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

## 7. Boxing vs. Unboxing

- Le **Boxing** permet de convertir un **Value Type** (ex. `int`, `struct`, `bool`) en une valeur utilisable comme **Reference Type** (ex. `object` ou une interface).
- **Ce qui se passe :**
  1. De la mémoire est allouée dans le **Heap** pour contenir la valeur et les métadonnées de l'objet.
  2. La valeur est copiée dans cette nouvelle allocation.
  3. Une référence (pointer) vers l'objet créé est retournée.
- **Exemple :**

```c#
int num = 42;     // Value Type local (souvent dans la Stack)
object obj = num; // BOXING : copie de 'num' dans un objet du Heap
```

### Unboxing (Heap → Value Type)

- Le **Unboxing** permet de récupérer un Value Type à partir d'un objet boxed. En C#, une conversion explicite est généralement nécessaire.

### Generics

- Avant C# 2.0 (2005), il n'y avait pas de **generics**. Pour créer des collections pouvant contenir plusieurs types (`IntList`, `StringList`, `CustomerList`, etc.), on utilisait notamment `System.Object`, la classe de base commune des types .NET.
- Un `ArrayList` stockait des références `object` dans un `object[]`. Il pouvait donc contenir des `int`, des `string` ou des objets de classes différentes, avec du Boxing pour les Value Types.
- Les **Generics** permettent de préciser le type, par exemple `List<T>`. Pour la génération du code machine, c'est le **CLR et le JIT au runtime** qui gèrent la spécialisation et le partage de code.

```text
IL Code (List<T>)
   │
   ├── JIT compile List<int>    ──► Code machine spécialisé pour les int 32 bits
   ├── JIT compile List<double> ──► Code machine spécialisé pour les double 64 bits
   ├── JIT compile List<string> ──┐
   └── JIT compile List<Person> ──┴─► Code machine souvent partagé entre Reference Types
```

- **Value Types (`List<int>`, `List<DateTime>`) :** Le CLR peut créer du code natif spécialisé pour chaque type.
- Le CLR réutilise les types et le code générés au cours de la vie du processus.
- Quand un type generic fermé comme `List<int>` a déjà été compilé, il n'est pas nécessaire de recréer son code machine et ses métadonnées à chaque utilisation.

# 7- Le Heap

## 7.1 **Le Managed Heap & Garbage Collector**

- La mémoire managée (*managed memory*) est la mémoire gérée par le GC, qui la libère lorsqu'elle n'est plus utilisée.

- La mémoire non managée (*unmanaged memory*) est allouée directement via des méthodes qui renvoient un pointeur. On l'utilise assez peu en C# et elle doit être libérée manuellement.

```c#

IntPtr ptr = Marshal.AllocHGlobal(100);

// Alloue 100 octets de mémoire non managée.

// Il faut la libérer manuellement.

Marshal.FreeHGlobal(ptr);

```

1. Le **managed heap** est une zone mémoire utilisée par le runtime .NET pour stocker les objets managés. Quand on fait `Person p = new Person();`, un objet est alloué sur le heap et `p` stocke une référence vers cet objet (`p` peut se trouver sur la stack ou sur le heap). L'objet existe indépendamment de la variable qui le référence.

2. Pourquoi a-t-on besoin d'un GC ? Imaginons :

```c#

void Process()

{

    Person p = new Person();

    p.Name = "John";

}

```

Quand `Process` se termine, la variable `p` disparaît, mais la mémoire allouée à l'objet `Person` sur le heap n'est pas immédiatement libérée.

- **Comment fonctionne le GC ?** Pour les collectes ordinaires avec compaction, on peut résumer le processus en trois étapes :

  - **Étape 1 — Mark :** le GC part des *GC Roots*, suit les références et identifie les objets accessibles. Les objets inaccessibles sont considérés comme du *garbage*.

  - **Étape 2 — Relocate :** le GC détermine où déplacer les objets survivants et met à jour les références qui pointent vers eux.

  - **Étape 3 — Compact :** les objets survivants sont regroupés pour supprimer les espaces vides et réutiliser la mémoire.

- Certaines phases du GC nécessitent de suspendre les threads managés : c'est une **GC pause** ou *stop-the-world pause*. Le *background garbage collection* permet toutefois d'effectuer une partie du travail du GC en parallèle de l'application.

- **Qu'est-ce qui déclenche généralement un GC ?**

![[Pasted image 20261122191323.png]]

- **Le GC peut-il collecter des références circulaires ?**

```c#

class Person { public Address Address { get; set; } }

class Address { public Person Owner { get; set; } }

Person p = new Person();

Address a = new Address();

p.Address = a;

a.Owner = p;

p = null;

a = null;

```

Même si les deux objets se référencent mutuellement, si aucun n'est accessible depuis une *GC Root*, ils peuvent être collectés. Le GC ne compte pas les références : il vérifie l'accessibilité.

![[Pasted image 20261122191517.png]]

## 7.2 **GC Generations, SOH & LOH**

**Imagine une application ASP.NET Core avec 500 000 objets en mémoire. Le GC doit-il tous les examiner chaque fois qu'il récupère de la mémoire ?** Ce serait inefficace.

.NET résout ce problème avec le **garbage collection générationnel**, basé sur l'*hypothèse générationnelle* (*generational hypothesis*) :

> La plupart des objets meurent jeunes. Les objets ayant déjà survécu un certain temps ont plus de chances de rester en vie.

**3 grandes régions :**

- **1 — SOH (Small Object Heap) :** zone où la plupart des objets managés ordinaires sont alloués. Elle contient 3 générations :

  ![[Pasted image 20261122193401.png]]

  - **GEN 0 :** la plupart des petits objets sont initialement alloués en Gen 0. Elle est collectée fréquemment. Si un objet est inaccessible pendant une collecte Gen 0, sa mémoire est récupérable. S'il survit, il est normalement promu en Gen 1.

  - **GEN 1 :** sert de tampon entre les objets à courte et à longue durée de vie. Ses objets ont survécu à au moins une collecte Gen 0. S'ils survivent à une collecte Gen 1, ils sont normalement promus en Gen 2.

  - **GEN 2 :** contient des objets qui ont survécu plus longtemps, par exemple des singletons, caches applicatifs ou objets de configuration. Ils y restent jusqu'à devenir inaccessibles puis être collectés.

  - Une **collecte Gen 1** collecte la Gen 1 **et toutes les générations plus jeunes**, pas uniquement la Gen 1.

  ![[Pasted image 20261122194035.png]]

- **2 — LOH (Large Object Heap) :**

  - Les gros objets (par défaut, taille totale d'au moins **85 000 octets**) sont directement alloués sur le LOH, sans passer par la Gen 0.

  - Les gros objets sont généralement **collectés lors des collectes Gen 2**.

  ![[Pasted image 20261122194236.png]]

- **3 — POH (Pinned Object Heap) :**

  - Parfois, .NET a besoin que l'adresse mémoire d'un objet reste stable.

  - Normalement, le GC peut déplacer les objets managés pendant la compaction, mais un **pinned object** ne peut pas être déplacé tant qu'il est épinglé.

  - Le POH est une zone spéciale pour certains objets explicitement alloués comme objets épinglés.

- Une collecte d'une génération supérieure peut être déclenchée lorsque les besoins d'allocation ne sont pas satisfaits par la génération actuelle ou lorsque la génération suivante contient beaucoup d'objets survivants.
# 8 - Casting
Le **casting** consiste à convertir une valeur ou une référence d'un type vers un autre type.
- 1 Converstion Implicit : Une conversion implicite est effectuée automatiquement par le compilateur, sans avoir besoin d'écrire un cast.
	- ```c#
	int age = 25;
	long ageLong = age; // Implicit conversion
	
	
	//2nd example
class Animal { }
class Dog : Animal { }

Dog dog = new Dog();
Animal animal = dog; // Implicit upcasting
	  ```
	 -  ça fonctionne  Parce qu'un `long` (64 bits) peut représenter toutes les valeurs possibles d'un `int` (32 bits).
- 2 Conversion Explicite : 
	- Une conversion explicite nécessite une intervention du développeur, généralement avec la syntaxe `(Type)`
	- ```c#
	double price = 19.99;
	int roundedPrice = (int)price;
	Console.WriteLine(roundedPrice); // 19
	
	//2nd example 
Animal animal = new Dog();

Dog dog = (Dog)animal; // OK cuz animal is Dog deepdown, if it was a cat excpetion 

	```

- to check if a type is castable before casting ( and therefore ctaching the exception) use is or as 
- ```c#
  if (animal is Dog dog)
{
    Console.WriteLine("C'est un chien !");
}
Dog? dog = animal as Dog;

if (dog != null)
{
    Console.WriteLine("C'est un chien !");
}
  ```
- 3 Définir comportenet de Casting pour ses types :
- ```c#
  //exmeple de class tempreature , on veut convertir un double en temp implicitement 
  // on veut aussi convertir un temp en int , on perdera le décimal donc on le rendre explicit 
  public class Temperature
{
    public double Celsius { get; set; }

    public Temperature(double celsius)
    {
        Celsius = celsius;
    }

    // double → Temperature
    public static implicit operator Temperature(double value)
    {
        return new Temperature(value);
    }

    // Temperature → int
    public static explicit operator int(Temperature temperature)
    {
        return (int)temperature.Celsius;
    }
}

Temperature temperature = 36.8; // Implicit

int value = (int)temperature;    // Explicit

Console.WriteLine(value);       // 36

//utilisation 
  ```
# 9-Closures en C#

- **Closure** : C'est le couple formé par une fonction (souvent une lambda) **et** les variables extérieures qu'elle embarque avec elle. Même si la méthode parente est finie, la closure garde l'accès à ces variables.
    
- **Capturing** : C'est le fait pour une lambda d'utiliser une variable déclarée en dehors de son propre bloc. Si elle n'y touche pas, la variable n'est pas capturée.
    
- **Hoisting** : C'est le compilateur qui « hisse » la variable capturée hors de la **stack** (où elle mourrait à la fin de la méthode) pour la poser sur le **heap**, afin qu'elle survive assez longtemps.
## Exemple de `DisplayClass`
Tu écris ça :

```c#
int x = 10;
Action act = () => x++;
```

Le compilateur génère en gros une `DisplayClass` sur le **heap** :
```c#
private sealed class DisplayClass
{
    public int x;
    public void Body() => x++;
}

var d = new DisplayClass { x = 10 };
Action act = d.Body;
```

`x` n'est plus une variable locale sur la **stack**, c'est un champ d'objet sur le **heap**.

  

## Impact sur les threads dans une fonction

Si tu déclares `int x` dans une méthode et que tu lances 3 threads qui modifient `x` via une lambda :

- **Pas de copie privée par thread** : `x` est hoisté sur le **heap** dans une `DisplayClass`.
    
- **Mémoire partagée** : Les 3 threads pointent vers le **même** `d.x`.
    
- **Race condition** : Sans synchro (`Interlocked.Increment(ref d.x)` ou `lock`), les threads s'écrasent entre eux et tu perds des incréments.

# 10- Equality (operators, Equals, IEquatable)

Pour définir une égalité personnalisée, il y a 4 manières :

- 1. **Égalité avec les opérateurs :**

  ```csharp

  public static bool operator ==(Product? left, Product? right)

  {

      if (ReferenceEquals(left, right))

          return true;

      if (left is null || right is null)

          return false;

      return left.Id == right.Id;

  }

  public static bool operator !=(Product? left, Product? right)

  {

      return !(left == right);

  }

  // Usage

  bool equal = p1 == p2;

  ```

  - Important : surcharger `==` et `!=` ne modifie pas automatiquement `Equals()`. Il faut garder leur logique cohérente avec `Equals()` et `GetHashCode()`.

- 2. **`Object.Equals()`**

  ```csharp

  public class Product

  {

      public int Id { get; init; }

      public string Name { get; init; } = "";

      public override bool Equals(object? obj)

      {

          if (obj is not Product other)

              return false;

          return Id == other.Id;

      }

      public override int GetHashCode()

      {

          return Id.GetHashCode();

      }

  }

  // Usage

  var p1 = new Product { Id = 1, Name = "Keyboard" };

  var p2 = new Product { Id = 1, Name = "Mouse" };

  Console.WriteLine(p1.Equals(p2)); // True

  ```

  - **Pourquoi faut-il aussi implémenter `GetHashCode()` dans ce cas ?**

    - Parce que les collections comme `Dictionary<TKey, TValue>` et `HashSet<T>` utilisent des hash codes pour organiser et retrouver leurs éléments.

    - La règle fondamentale est : si `a.Equals(b)` est `true`, alors `a.GetHashCode()` et `b.GetHashCode()` doivent produire le même résultat.

    - L'inverse n'est pas nécessairement vrai : deux objets différents peuvent avoir le même hash code.

    - Par ailleurs, les données utilisées pour calculer le hash code ne devraient pas changer pendant que l'objet est utilisé comme clé d'un dictionnaire ou membre d'un `HashSet<T>`.

    - C'est notamment pour ça que j'ai utilisé `init` au lieu de `set` pour `Id`.

  - Les collections basées sur le hash (`Dictionary<TKey, TValue>`, `HashSet<T>`) utilisent d'abord `GetHashCode()` pour trouver un emplacement, puis `Equals()` pour vérifier l'égalité.

- 3. **`IEquatable<T>` — La manière recommandée pour les types personnalisés**

  - Permet d'utiliser une comparaison fortement typée.

  - Les collections génériques basées sur le hash utilisent généralement cette méthode `Equals(T?)` via `EqualityComparer<T>.Default`, si `IEquatable<T>` est implémentée. Sinon, elles s'appuient sur `Equals(object?)` (redéfini ou hérité).

  ```csharp

  public sealed class Product : IEquatable<Product>

  {

      public int Id { get; init; }

      public string Name { get; init; } = "";

      public bool Equals(Product? other)

      {

          if (other is null)

              return false;

          return Id == other.Id;

      }

      public override bool Equals(object? obj)

          => obj is Product other && Equals(other);

      public override int GetHashCode()

          => Id.GetHashCode();

  }

  ```

  - Pour les collections génériques basées sur le hash (`Dictionary<TKey, TValue>`, `HashSet<T>`) avec le comparateur par défaut, la comparaison entre deux `Product` utilise `IEquatable<Product>.Equals(Product?)` et `GetHashCode()`. Elles n'ont pas besoin d'appeler `Equals(object?)` pour ce chemin de comparaison.

  - **Important :** il reste recommandé de redéfinir `Equals(object?)` pour assurer la cohérence de l'égalité avec les autres appels/API .NET. Implémenter `IEquatable<T>` seul ne modifie pas l'opérateur `==`.

- 4. **`IEqualityComparer<T>`**

  - Interface qui permet de définir un comparateur d'égalité personnalisé pour un type, **à l'extérieur du type**, sans toucher à son code. C'est utile quand la logique change selon le contexte : on peut avoir plusieurs implémentations de l'égalité pour le même type et les passer à différentes méthodes comme `Distinct()` ou à des collections comme `Dictionary`.

  ```csharp

  public class ProductNameComparer : IEqualityComparer<Product>

  {

      public bool Equals(Product? x, Product? y)

      {

          if (ReferenceEquals(x, y)) return true;

          if (x is null || y is null) return false;

          return StringComparer.OrdinalIgnoreCase.Equals(x.Name, y.Name);

      }

      public int GetHashCode(Product obj)

      {

          return StringComparer.OrdinalIgnoreCase.GetHashCode(obj.Name);

      }

  }

  // Usage

  var p1 = new Product { Id = 1, Name = "Keyboard" };

  var p2 = new Product { Id = 2, Name = "KEYBOARD" };

  var comparer = new ProductNameComparer();

  Console.WriteLine(comparer.Equals(p1, p2)); // True

  var products = new List<Product> { p1, p2 };

  var uniqueProducts = products.Distinct(new ProductNameComparer());

  var uniqueSet = new HashSet<Product>(new ProductNameComparer());

  ```

  - Important : les collections basées sur le hash et les méthodes LINQ qui acceptent un comparateur d'égalité utilisent celui qu'on passe explicitement. Sinon, elles utilisent `EqualityComparer<T>.Default`, qui privilégie `IEquatable<T>` si elle est implémentée, et utilise autrement `Equals(object?)` (redéfini ou hérité). Le hash code doit rester cohérent avec la règle d'égalité utilisée.

  - Donc, en simplifiant : **comparateur personnalisé fourni → `IEquatable<T>` via le comparateur par défaut si disponible → `object.Equals` sinon**.

# 11 - Ordering/Comparing

- ![[Pasted image 20261125002938.png]]

- **Ordre (Ordering) :** est-ce qu'un objet est inférieur, égal ou supérieur à un autre ?

- 1. **Ordre avec les opérateurs :**

  ```csharp

  public static bool operator <(Product a, Product b)

      => a.Id < b.Id;

  public static bool operator >(Product a, Product b)

      => a.Id > b.Id;

  public static bool operator <=(Product a, Product b)

      => a.Id <= b.Id;

  public static bool operator >=(Product a, Product b)

      => a.Id >= b.Id;

  // Usage

  var p1 = new Product { Id = 10 };

  var p2 = new Product { Id = 20 };

  Console.WriteLine(p1 < p2); // True

  Console.WriteLine(p1 > p2); // False

  ```

  - Ces opérateurs doivent être définis par paires (`<` et `>`, `<=` et `>=`). Implémenter `IComparable<T>` ne les crée pas automatiquement.

- 2. **`IComparable<T>` — L'ordre naturel**

  ```csharp

  public class Product : IComparable<Product>

  {

      public int Id { get; init; }

      public string Name { get; init; } = "";

      public int CompareTo(Product? other)

      {

          if (other is null) return 1;

          return Id.CompareTo(other.Id);

      }

  }

  ```

  - ![[Pasted image 20261125003432.png]]

  - À retenir : pour comprendre le signe retourné, imagine `this.CompareTo(other) < 0` ⇒ `this < other`. Si le résultat vaut `0`, les éléments sont équivalents pour l'ordre ; s'il est positif, `this > other`.

- 3. **`IComparer<T>` — Un ordre personnalisé réutilisable**

  - Tu peux définir un (ou plusieurs) comparateur externe.

  ```csharp

  public class ProductNameSortComparer : IComparer<Product>

  {

      public int Compare(Product? x, Product? y)

      {

          if (ReferenceEquals(x, y)) return 0;

          if (x is null) return -1;

          if (y is null) return 1;

          return StringComparer.OrdinalIgnoreCase.Compare(x.Name, y.Name);

      }

  }

  ```

  - Ces comparateurs peuvent être passés à des méthodes de tri comme `List<T>.Sort()` ou `OrderBy()` (si on trie des clés de type `Product`), ainsi qu'à des collections triées (`SortedDictionary`, `SortedList`, `SortedSet`, etc.).

- 4. **Ordre de choix du comparateur :**

  - **`IComparer<T>` explicite ou `Comparison<T>` :** si tu passes un `IComparer<T>` (par exemple à `new SortedSet<T>(comparer)` ou `.OrderBy(keySelector, comparer)`) ou un délégué `Comparison<T>` (par exemple à `list.Sort((a, b) => ...)`), .NET utilise la règle fournie pour cette opération.

  - **`IComparable<T>` :** si aucun comparateur n'est fourni et que `T` implémente `IComparable<T>`, `Comparer<T>.Default` s'appuie sur `CompareTo(T)`.

  - **`IComparable` non générique :** si `IComparable<T>` n'est pas disponible, le comparateur par défaut peut utiliser `IComparable.CompareTo(object?)`.

  - **Sinon, échec de comparaison (pas de fallback vers `Object`) :** si aucun ordre compatible n'est défini et qu'aucun comparateur n'est fourni, le tri échoue à l'exécution (souvent avec `InvalidOperationException` pour `List<T>.Sort()`, qui peut encapsuler une exception liée à la comparaison). Une contrainte générique comme `where T : IComparable<T>` peut aussi empêcher la compilation.

  - Donc, si tu veux utiliser `IComparable<T>`, tu implémentes l'interface et tu appelles ta méthode ou ta collection sans fournir de comparateur. Sinon, tu définis un `IComparer<T>` et tu le passes explicitement.

  - `Comparer<T>.Default` est le comparateur d'ordre par défaut ; ce n'est pas lui qui choisit un comparateur personnalisé fourni explicitement à une méthode.

  - ![[Pasted image 20261125005119.png]]
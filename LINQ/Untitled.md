## 🔹 LINQ – `Any()`

### 🧠 Description
- `Any()` permet de tester une condition sur les éléments d’une liste  
- Il retourne un booléen (`true` / `false`)  
- Il est plus performant que `Count() > 0`

---

### ✅ Sans argument
```csharp
// Any sans argument retourne true si la liste n'est PAS vide
var isFilled = people.Any();
var isEmpty = !people.Any();

if (people.Any())
{
    Console.WriteLine(people.Count);

```
### ✅ Avec un prédicat
```c#
// Vérifie s'il existe une personne avec Age = 90
var age90Exists = people.Any(p => p.Age == 90);
Console.WriteLine($"Age90Exists: {age90Exists}");

// Vérifie s'il existe une personne avec un salaire > 1000
var hasSalaryOver1k = people.Any(p => p.Salary > 1000);
Console.WriteLine($"HasSalaryOver1k: {hasSalaryOver1k}");
```

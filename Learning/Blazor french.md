
# 🧭 Blazor — Roadmap Jour 1 (Orienté Entretien)

> Objectif : te donner une vision claire et “interview-ready” de **Blazor**, avec un vocabulaire propre, une structure logique, et des points clés faciles à réciter.

---

## 1) 🛰️ Vue d’ensemble & Positionnement

- **Blazor** est un framework **UI front-end** dans l’écosystème **ASP.NET Core**.
- Il permet de créer des applications web **interactives** en utilisant **C#** (au lieu de JavaScript).
- Architecture **component-based** (comme React / Angular / Vue).
- Blazor gère principalement :
  - **Rendering UI**
  - **État (state)**
  - **Événements (events)**
- La logique back-end reste généralement dans :
  - **ASP.NET Core Web API** (ou Minimal APIs)
- **HTML/CSS** restent indispensables.
- **JavaScript** est **optionnel** via **JS Interop** (quand tu as besoin d’accéder au DOM ou à une lib JS).

✅ Phrase d’entretien :
> “Blazor est un framework front-end orienté composants dans ASP.NET Core, qui permet de construire des UI interactives en C#, tout en consommant des APIs côté back.”

---

## 2) 🧩 Modèles d’hébergement (Hosting Models)

Blazor propose principalement **deux modèles**, qui définissent **où s’exécute le code C#**.

### 2.1 Blazor Server
- Le code C# s’exécute **sur le serveur**.
- Le navigateur reçoit :
  - HTML initial
  - un petit runtime JavaScript
- Communication via **SignalR** (connexion persistante).
- Quand l’utilisateur interagit :
  1) le navigateur capture l’événement (via JS)
  2) l’événement est envoyé au serveur
  3) le serveur exécute le code C#
  4) Blazor renvoie uniquement les **différences du DOM** (diffs) au navigateur

✅ Avantages
- Très **rapide à démarrer**
- **Stateful** (l’état vit côté serveur)
- UI interactive “SPA-like”

⚠️ Inconvénients
- Dépend d’une **connexion stable**
- Impact sur la **scalabilité serveur** (sessions/connexions)

---

### 2.2 Blazor WebAssembly (WASM)
- Le code C# s’exécute **dans le navigateur**.
- C# tourne dans un runtime **.NET compilé en WebAssembly**.
- Communication avec le back via **HTTP APIs** (comme React/Angular).

✅ Avantages
- Meilleure **scalabilité**
- Expérience **client-side SPA**
- Peut fonctionner **partiellement offline** (si cache/stratégie PWA)

⚠️ Inconvénients
- **Chargement initial** plus lourd (runtime + assemblies)
- Le navigateur doit télécharger les ressources au début

---

### 2.3 Blazor Server ≠ MVC (important en entretien)
- **MVC** : renvoie du **HTML complet** à chaque requête (modèle stateless).
- **Blazor Server** :
  - envoie l’UI initiale puis fonctionne via **SignalR**
  - renvoie des **événements + DOM diffs**, pas des pages entières
  - conserve l’état du composant côté serveur

✅ Phrase d’entretien :
> “Blazor Server n’est pas du MVC : ce n’est pas du rendu HTML complet à chaque action, mais un modèle interactif basé sur SignalR et des diffs du DOM.”

---

---

### 2.5 WebAssembly (WASM) en 3 lignes
- **WebAssembly** = format binaire d’exécution (pas un langage).
- Conçu pour exécuter du code **vite et en sécurité** dans le navigateur.
- Supporté nativement par **Chrome / Edge / Firefox / Safari**.

---

## 3) 🏗️ Structure d’un projet Blazor (bases)

### 3.1 `App.razor` — composant racine
Rôle :
- Composant **root**
- Contient le **routing**
  - `<Router>`
  - `<RouteView>`
  - UI “NotFound” / erreurs

🎯 Mental model :
> “C’est lui qui décide quelle page (composant routé) afficher selon l’URL.”

---

### 3.2 `MainLayout.razor` — layout global
Rôle :
- Définir la structure commune :
  - navbar, header, footer…
- Contient `@Body` → zone où la page est injectée

🎯 Mental model :
> “Layout = coquille globale, Pages = contenu injecté dans `@Body`.”

---

### 3.3 Dossier `Pages`
- Contient des composants **routables**
- Chaque page a un `@page "/route"`

➡️ Une **page** = un **composant** + une **route**

---

### 3.4 Dossier `Shared` / `Layouts` / `Components`
- Composants réutilisables (non-routables par défaut)
  - NavMenu, header, composants UI…

---

## 4) ✍️ Syntaxe Razor (essentiel)

- Razor = **HTML + C#**
- On introduit du C# avec `@`
- Tu peux faire :
  - `@if`, `@foreach`
  - expressions (`@x`, `@(x + 1)`)
- La logique plus longue va dans `@code`
- `@code` est compilé comme une **classe C#**
- Le markup peut lire/afficher les membres du `@code`

Exemples :
```razor
<p>@name</p>

@if (isLoading)
{
  <p>Chargement...</p>
}

@code {
  private string name = "Ihssan";
  private bool isLoading = false;
}
````

---

## 5) 🧱 Composants : Page vs Component

- Un composant Blazor = **markup + état + logique**
    
- Chaque fichier `.razor` définit un composant.
    

### Page (routable)

- contient `@page "/route"`
    
- accessible via URL
    

### Component (non-routable)

- pas de `@page`
    
- utilisé à l’intérieur d’autres composants : `<MyComponent />`
    

Conventions utiles :

- Nommage en **PascalCase**
    
- Le nom du fichier correspond au tag :
    
    - `MyButton.razor` → `<MyButton />`
        
- Préfixe `_Component` : convention (pas obligatoire)
    

---

## 6) 🧭 Routing & Navigation

### 6.1 Routable vs Non-routable

- **Routable** : a `@page`, accessible par URL
    
- **Non-routable** : pas de `@page`, utilisé par composition
    

### 6.2 Paramètres de route

- Exemple :
    
    - `@page "/users/{id}"`
        
    - typage possible : `@page "/users/{id:int}"`
        

Dans le composant :

```csharp
[Parameter] public int Id { get; set; }
```

### 6.3 Navigation (à connaître)

- Navigation déclarative : `NavLink` (gère l’état actif)
    
- Navigation programmatique : `NavigationManager.NavigateTo("/path")`
    

---

## 7) 🧷 Paramètres (Props) : Parent → Enfant

- Le parent passe des données via attributs :
    

```razor
<MyButton Text="Clique" Disabled="@isDisabled" />
```

- L’enfant reçoit via `[Parameter]` :
    

```csharp
[Parameter] public string Text { get; set; } = "";
[Parameter] public bool Disabled { get; set; }
```

✅ Important :

- Flux de données **one-way** : Parent → Child
    
- Le parent doit être la **source de vérité** (single source of truth)
    
- L’enfant **ne modifie pas** l’état du parent directement
    

➡️ Si l’enfant veut “changer quelque chose” → il **notifie** le parent (événement), et le parent met à jour son state.

---

## 8) 🔥 State & Data Flow (le mental model le plus important)

> **UI = f(state)**

- Quand l’état change → Blazor **re-render** → l’UI se met à jour.
    
- Donc :
    
    - state propre
        
    - logique claire
        
    - éviter les mutations “cachées”
        

---

## 9) 🔁 Two-way Binding (`@bind`)

- `@bind` = “syntax sugar”
    
    - lie la valeur + l’événement de changement automatiquement
        
- Idéal pour formulaires et état local simple
    

Exemple :

```razor
<input @bind="name" />
<p>@name</p>
```

Quand tu veux plus de contrôle :

- utiliser `value` + `@oninput` / `@onchange`
    

---

## 10) 🧨 Events & `EventCallback`

- `EventCallback` : callback sans argument
    
- `EventCallback<T>` : callback avec argument typé
    

Exemple :

```csharp
[Parameter] public EventCallback OnSave { get; set; }
[Parameter] public EventCallback<int> OnSelected { get; set; }
```

---

## 11) ♻️ Cycle de vie (Lifecycle)

### Concept

Le cycle de vie = comment un composant :  
**se crée → reçoit des paramètres → se rend → se met à jour → se détruit**

### Méthodes principales

1. `OnInitialized / OnInitializedAsync`
    

- **une seule fois** au démarrage
    
- setup initial, premier appel API
    

2. `OnParametersSet / OnParametersSetAsync`
    

- à chaque réception/modification des paramètres
    
- utile quand un `[Parameter]` change (ex : `Id`)
    

3. `OnAfterRender / OnAfterRenderAsync(firstRender)`
    

- après le rendu HTML
    
- utile pour JS interop, focus, DOM stuff
    
- `firstRender=true` uniquement la 1ère fois
    

4. `ShouldRender()`
    

- décider si on re-render
    
- optimisation perf (cas spécifiques)
    


### Ordre (1er rendu)

`OnInitialized → OnParametersSet → Render → OnAfterRender(firstRender:true)`

### Ordre (paramètre change)

`OnParametersSet → Render → OnAfterRender(firstRender:false)`

---

## 12) 📦 Imports & Organisation du code

### 12.1 Imports dans les composants

Tu peux écrire des `@using` dans un composant, mais ce n’est pas optimal.

### 12.2 `_Imports.razor` (important)

- Fichier central pour les `@using`, `@inject`, etc.
    
- Évite de répéter partout
    

### 12.3 Namespaces

- Standard C# : organiser tes composants et services proprement
    

### 12.4 Code-behind (pattern)

- Séparer UI et logique via `partial class`
    
    - `MyComp.razor`
        
    - `MyComp.razor.cs`
        

✅ Bon pour :

- lisibilité
    
- tests
    
- gros composants
    

---

## 13) 🧠 Mental Model (ultra important)

- Un composant = une **classe**
    
- Les variables dans `@code` sont de l’**état**
    
- Deux catégories de données :
    
    1. **Paramètres** (`[Parameter]`) : viennent du parent
        
    2. **État local** : interne au composant
        

### Comment Blazor détecte les changements

- Si tu modifies le state dans un event handler → Blazor re-render automatiquement
    
- Sinon, parfois tu appelles :
    
    - `StateHasChanged()` (cas spécifiques : timer, callback externe, etc.)
        

✅ Réflexe entretien :

> “Je distingue clairement ce qui vient du parent (Parameters) et ce qui est du state local. L’UI est la projection du state, donc je garde un flux de données propre et je remonte les actions via EventCallback.”

---

# ✅ Mini pitch (30 secondes — entretien)

> “Blazor est un framework UI orienté composants dans ASP.NET Core. Il permet de développer des interfaces web interactives en C#. On a deux hosting models : Server (C# tourne sur le serveur via SignalR et DOM diffs) et WebAssembly (C# tourne dans le navigateur via runtime .NET WASM et consomme des APIs HTTP). Les composants utilisent Razor (HTML + C#), des paramètres pour le flux parent→enfant, EventCallback pour remonter les événements, et un cycle de vie clair (OnInitialized, OnParametersSet, OnAfterRender, Dispose).”

```

If you want, I can also:
- add **tiny code examples** under each section (super helpful for interviews), or
- make a **1-page cheat sheet** version (ultra condensed).
```
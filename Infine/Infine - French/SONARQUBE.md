## 1️⃣ What is SonarQube and why do we use it?

### Simple definition

SonarQube (or SonarCloud) is a **static analysis platform**:

- Scans your code (C#, JS, SQL, etc.)
    
- Detects:
    
    - **Bugs** (real potential errors)
        
    - **Vulnerabilities** (security issues)
        
    - **Code Smells** (bad design / maintainability issues)
        
- Tracks:
    
    - **Coverage**
        
    - **Code duplication**
        
    - **Complexity**
        
    - **Technical debt**
        

It then gives a **Quality Gate**: ✅ pass / ❌ fail.

### Interview sentence

> “We use SonarQube to automatically analyze code quality and security in our pipelines. It runs after the build/tests and applies a quality gate on new code to avoid adding bugs, vulnerabilities, and debt.”

---

## 2️⃣ Key metrics and concepts in Sonar

The important ones you should know and be able to name:

### 🐛 Bugs

Potential defects that can cause wrong behavior (null ref, bad conditions, etc.).

### 🔐 Vulnerabilities

Security problems (SQL injection, hardcoded credentials, insecure configs).

### 🧹 Code Smells

Not bugs yet, but bad practices that make the code hard to maintain (duplicate logic, huge methods, weird conditions).

### 📊 Coverage

% of code executed by tests (unit tests mainly).  
Sonar shows:

- overall coverage
    
- coverage on **new code**
    

### 📎 Duplications

Same or very similar code repeated in multiple places.

### 🧠 Maintainability / Reliability / Security ratings

Letters like A, B, C, … summarizing how bad things are in that axis.

### Interview sentence

> “SonarQube classifies findings into bugs, vulnerabilities, and code smells, and computes metrics like coverage, duplications, and maintainability. We mostly watch the quality gate status and coverage on new code.”

---

## 3️⃣ Sonar + CI/CD: when and how it runs

Typical .NET + Sonar flow in CI:

1. **Build step**  
    `dotnet build`
    
2. **Test step with coverage**  
    `dotnet test` with a coverage report (e.g. coverlet)
    
3. **Sonar analysis step**
    
    - Sonar scanner or `SonarScanner for MSBuild` runs on the build agent
        
    - It reads:
        
        - Source code
            
        - Test/coverage results
            
        - Branch info, PR info
            
    - Sends the analysis result to the SonarQube server / SonarCloud
        
4. **Quality Gate decision**
    
    - Sonar evaluates rules (no new critical issues, coverage ≥ X%, etc.)
        
    - The CI job can **fail** if the quality gate is red
        

### Interview sentence

> “In our CI pipeline, after build and tests, we run SonarQube analysis on the build agent. Sonar evaluates a quality gate, and if it fails, the pipeline fails and we can’t merge or deploy.”

A **Quality Gate** in SonarQube is a set of **pass/fail criteria** that an application's codebase must satisfy before it can be considered ready for the next phase of its lifecycle
SonarQube is customizable , can desactivate activate rules , or write a new rule with SDK
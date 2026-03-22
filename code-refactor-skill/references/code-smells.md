# Code Smells Reference

Complete catalog of 22 code smells organized by category, with detection heuristics and recommended refactoring techniques.

Based on content from [refactoring.guru/refactoring/smells](https://refactoring.guru/refactoring/smells).

---

## BLOATERS

Code, methods and classes that have grown to gargantuan proportions. They accumulate over time as the program evolves, especially when nobody makes an effort to eradicate them.

### Long Method

**What it is:** A method containing too many lines of code — generally anything over ~10 lines should raise questions.

**Signs:**
- Method is hard to follow or explain
- Multiple levels of indentation
- Inline comments explaining blocks of logic

**Why it happens:** Developers keep adding lines to an existing method rather than extracting new ones. It's always easier to add than to restructure.

**How to fix:**
- **Extract Method** — break functionality into smaller, focused methods with descriptive names
- If local variables and parameters interfere with extraction: **Replace Temp with Query**, **Introduce Parameter Object**, or **Preserve Whole Object**
- If none of those work: **Replace Method with Method Object**
- Conditional and loop bodies are good candidates for extraction

---

### Large Class

**What it is:** A class with too many fields, methods, or lines — doing too much and violating single responsibility.

**Signs:**
- Class has many unrelated responsibilities
- Difficult to understand at a glance
- Multiple developers frequently editing the same class

**Why it happens:** Features get added progressively without refactoring. The class becomes a "god object."

**How to fix:**
- **Extract Class** — split into separate focused classes
- **Extract Subclass** — when a subset of features is only used sometimes
- **Extract Interface** — to identify logical groupings of operations
- For GUI classes: move data and behavior to a separate domain object (**Duplicate Observed Data**)

---

### Primitive Obsession

**What it is:** Using primitives instead of small objects for simple tasks (currency, ranges, phone numbers, special strings for type codes, etc.).

**Signs:**
- Constants or magic numbers for encoding information
- String constants used as field names in data structures
- Numeric or string fields that represent concepts (e.g., `$100` stored as an integer)

**Why it happens:** Developers reach for primitives to avoid "one more small class." Over time these accumulate.

**How to fix:**
- **Replace Data Value with Object** — wrap primitives in meaningful domain classes
- **Replace Type Code with Class**, **Replace Type Code with Subclasses**, or **Replace Type Code with State/Strategy** for type-encoded fields
- **Extract Class** or **Introduce Parameter Object** to group related primitives
- **Replace Array with Object** when arrays hold mixed-type data

---

### Long Parameter List

**What it is:** More than 3-4 parameters in a method signature.

**Signs:**
- Hard to understand what each parameter means
- Many boolean flags
- Frequently passing `null` for unused parameters

**Why it happens:** Parameters added over time to avoid object dependencies, or after merging multiple algorithms into one method.

**How to fix:**
- **Replace Parameter with Method Call** — if a value can be obtained from another object
- **Preserve Whole Object** — pass the object instead of extracting its fields
- **Introduce Parameter Object** — group related parameters into a class

---

### Data Clumps

**What it is:** Groups of variables that appear together in multiple places (e.g., database connection fields, address fields).

**Signs:**
- Same 3-4 variables repeatedly passed together
- Same field groups in multiple classes
- Groups of parameters that always travel together

**Why it happens:** Copy-paste development; failure to recognize recurring patterns.

**How to fix:**
- **Extract Class** — turn the clump into its own object
- **Introduce Parameter Object** or **Preserve Whole Object** for method signatures
- **Litmus test**: delete one field from the group. If the others stop making sense alone, they belong together in a class

---

## OBJECT-ORIENTATION ABUSERS

Incomplete or incorrect application of object-oriented programming principles.

### Alternative Classes with Different Interfaces

**What it is:** Two classes perform the same function but have different method names or signatures.

**Signs:**
- Functionally equivalent classes with inconsistent naming
- Developers unaware a similar class already exists

**Why it happens:** Parallel development without communication, or lack of awareness of existing code.

**How to fix:**
- **Rename Method** — standardize naming across both classes
- **Move Method**, **Add Parameter**, or **Parameterize Method** to align signatures
- **Extract Superclass** if only part of the functionality overlaps
- Delete the redundant class after consolidation

---

### Refused Bequest

**What it is:** A subclass uses only some of the inherited methods and properties — the rest are unused or overridden to throw exceptions.

**Signs:**
- Subclass ignores most of the parent's interface
- Overridden methods that do nothing or throw "not supported"
- Inheritance used for code reuse rather than genuine "is-a" relationships

**Why it happens:** Inheritance created for convenience rather than conceptual alignment.

**How to fix:**
- If the subclass truly isn't the same type: **Replace Inheritance with Delegation**
- **Extract Superclass** — create a new parent with only the truly shared behavior
- **Push Down Method** / **Push Down Field** — move unused members out of the parent

---

### Switch Statements

**What it is:** Complex `switch`/`case` operators or long chains of `if/else if` for behavioral decisions, often duplicated across the codebase.

**Signs:**
- Same switch on a type code in multiple places
- Adding a new type requires touching many files
- Conditional logic selecting behavior based on object type

**Why it happens:** Incomplete application of polymorphism. Often the first solution before OOP thinking kicks in.

**How to fix:**
- **Replace Type Code with Subclasses** + **Replace Conditional with Polymorphism**
- **Replace Type Code with State/Strategy** when the type changes at runtime
- For simple cases that are isolated and don't multiply: acceptable to keep

**When switches are OK:** Factory methods that create objects; simple, isolated conditionals with no duplication

---

### Temporary Field

**What it is:** Object fields that get values only under certain circumstances and are empty/null the rest of the time.

**Signs:**
- Fields set only in specific method paths
- Null checks guarding field access throughout the class
- Hard to understand what the object's state means at any given time

**Why it happens:** Developers avoid long parameter lists by creating class-level fields instead of passing values through method calls.

**How to fix:**
- **Extract Class** — move the temporary fields and their operations into a separate class (a Method Object)
- **Introduce Null Object** — eliminate conditional null checks with a default-behavior stand-in

---

## CHANGE PREVENTERS

If changing something in one place requires changes in many other places, the design is fighting you.

### Divergent Change

**What it is:** A single class needs changes to many unrelated methods when implementing unrelated features.

**Signs:**
- "Every time we add a new [X], we have to change this class"
- Class modified for multiple unrelated reasons
- Many unrelated methods in a single class

**Why it happens:** Poor separation of concerns. The class has accumulated multiple responsibilities.

**How to fix:**
- **Extract Class** — one responsibility per class
- **Extract Superclass** or **Extract Subclass** for shared behavior across variants

---

### Shotgun Surgery

**What it is:** A single change requires small modifications scattered across many classes. The opposite of Divergent Change.

**Signs:**
- One feature change touches 10+ files
- Easy to miss a spot and introduce a bug
- A single responsibility spread thin across the codebase

**Why it happens:** Over-decomposition or responsibilities sliced incorrectly across classes.

**How to fix:**
- **Move Method** + **Move Field** — consolidate the scattered behavior into one class
- **Inline Class** — merge classes that have become too thin
- If no good host class exists, create one

---

### Parallel Inheritance Hierarchies

**What it is:** Creating a subclass for one class forces you to create a corresponding subclass for another class.

**Signs:**
- Mirrored class hierarchies (e.g., `FooProcessor` / `FooConfig` for every `Foo`)
- Prefixes or suffixes shared across two separate hierarchies

**Why it happens:** Hierarchies that grew beyond their initial design; accidental structural duplication.

**How to fix:**
- Make instances of one hierarchy reference instances of the other, then collapse one side
- **Move Method** + **Move Field** to eliminate the redundant hierarchy
- Sometimes acceptable if refactoring would produce worse code

---

## DISPENSABLES

Pointless and unneeded code whose absence would make the codebase cleaner.

### Comments

**What it is:** Methods filled with explanatory comments that exist because the code itself isn't clear enough.

**Signs:**
- Comments explaining *what* the code does (not *why*)
- Long block comments before simple operations
- Commented-out code left behind

**Why it happens:** Poorly written code compensated with narration instead of clarity.

**How to fix:**
- **Extract Variable** — give complex expressions a self-documenting name
- **Extract Method** — turn commented sections into well-named functions
- **Rename Method** — make the name say what the comment says
- **Introduce Assertion** — replace state-documenting comments with executable checks

**Legitimate comments:** Explaining *why* a non-obvious implementation choice was made; documenting complex algorithms that resist simplification

---

### Duplicate Code

**What it is:** Two or more code fragments that look nearly identical.

**Signs:**
- Copy-pasted blocks with minor variations
- Same fix applied in multiple places when a bug is found
- "I've seen this logic somewhere before"

**Why it happens:** Copy-paste development, time pressure, team coordination gaps.

**How to fix:**
- Same class: **Extract Method**
- Sibling subclasses: **Extract Method** + **Pull Up Field** / **Pull Up Constructor Body** / **Form Template Method**
- Unrelated classes: **Extract Superclass** or **Extract Class** for the shared logic
- Near-duplicates with variations: **Substitute Algorithm** for the simpler version

---

### Data Class

**What it is:** A class that contains only fields and their getters/setters — a dumb container with no behavior.

**Signs:**
- Public fields or only getters/setters
- No methods that operate on the data
- Client code doing all the work with the class's fields

**Why it happens:** Early-stage class design that was never completed; data extracted from another class without its operations.

**How to fix:**
- **Encapsulate Field** / **Encapsulate Collection** to protect access
- Look at client code using this class: **Move Method** to relocate operations into the data class
- After moving behavior in, review whether getters/setters can be tightened (**Hide Method**)

---

### Dead Code

**What it is:** Unused variables, parameters, fields, methods, or entire classes — leftovers from past requirements.

**Signs:**
- IDE warnings about unused symbols
- Unreachable branches in conditionals
- Methods never called outside tests

**Why it happens:** Requirements change, code gets replaced, but the old version isn't cleaned up.

**How to fix:**
- Delete it. Use version control to recover if needed.
- **Inline Class** or **Collapse Hierarchy** for unused classes
- **Remove Parameter** for unused method parameters
- Don't comment it out — delete it

---

### Lazy Class

**What it is:** A class that doesn't do enough to justify its existence.

**Signs:**
- Class with 1-2 trivial methods
- Class created "for future expansion" that never grew
- Class gutted during refactoring but never removed

**Why it happens:** Over-optimistic design for future needs; progressive responsibility migration.

**How to fix:**
- **Inline Class** — merge it into the class that uses it
- **Collapse Hierarchy** — combine thin subclasses with their parents

**Exception:** Intentionally kept for planned future development

---

### Speculative Generality

**What it is:** Unused abstractions, parameters, or code created "just in case" for future needs that never materialized.

**Signs:**
- Abstract classes with only one concrete subclass
- Unused method parameters
- Methods with names like `handleFutureCase` that are never called
- Delegation without purpose

**Why it happens:** Over-engineering; designing for hypothetical flexibility.

**How to fix:**
- **Collapse Hierarchy** for unused abstract classes
- **Inline Class** for unnecessary delegation
- **Inline Method** for unused utility methods
- **Remove Parameter** for unused parameters

---

## COUPLERS

Excessive coupling between classes, or coupling replaced by excessive delegation.

### Feature Envy

**What it is:** A method accesses data from another object more than from its own — it "envies" the other class's features.

**Signs:**
- Method uses multiple getters from another object
- Method could move to the other class and become simpler
- Data and operations living in different classes

**Why it happens:** Often emerges after moving fields to a data class without moving the operations too.

**How to fix:**
- **Move Method** — relocate the method to the class whose data it uses most
- **Extract Method** — if only part of the method envies another class, extract and move that part

**Exception:** Strategy and Visitor patterns intentionally separate data from behavior

---

### Inappropriate Intimacy

**What it is:** One class uses internal fields and methods of another, violating encapsulation boundaries.

**Signs:**
- Classes reaching into each other's private state
- Bidirectional dependencies between classes
- Changes to one class's internals breaking another

**Why it happens:** Poor boundary design; classes that evolved together without clear interfaces.

**How to fix:**
- **Move Method** / **Move Field** — relocate pieces to where they belong
- **Extract Class** — create an intermediary for shared concerns
- **Hide Delegate** — formalize the relationship
- **Change Bidirectional Association to Unidirectional** — cut unnecessary back-links
- **Replace Delegation with Inheritance** if subclass-superclass is the real relationship

---

### Incomplete Library Class

**What it is:** A third-party library doesn't provide the functionality you need, and you can't modify it.

**Signs:**
- Workarounds wrapping library calls
- Utility classes full of static methods for one library
- Wishing you could add a method to a library class

**Why it happens:** Library authors can't foresee every use case; your needs evolved beyond the library's scope.

**How to fix:**
- **Introduce Foreign Method** — add a few missing methods via a utility function that takes the library object as its first parameter
- **Introduce Local Extension** — create a wrapper subclass or decorator for substantial additions

---

### Message Chains

**What it is:** Calls chained through multiple objects: `a.getB().getC().getD().doSomething()`.

**Signs:**
- Long dot-chains or arrow-chains in code
- Client depends on the entire navigation path, not just the end result
- Breaking any intermediate class breaks the caller

**Why it happens:** Client code tightly coupled to object structure rather than asking for what it needs.

**How to fix:**
- **Hide Delegate** — have intermediate objects expose what clients need directly
- **Extract Method** + **Move Method** — relocate the logic closer to the data

**Caveat:** Don't over-apply — excessive delegation hiding creates the Middle Man smell

---

### Middle Man

**What it is:** A class whose only job is delegating calls to another class.

**Signs:**
- Majority of methods are one-line delegations
- Class adds no logic, transformation, or value
- Removing it would simplify the code with no loss

**Why it happens:** Over-correction from eliminating Message Chains; progressive emptying of a class through refactoring.

**How to fix:**
- **Remove Middle Man** — let clients talk directly to the end object
- **Inline Method** — for individual delegation methods worth removing
- **Replace Delegation with Inheritance** if the middle man genuinely extends behavior

**Exception:** Intentional patterns like Proxy, Decorator, or Facade

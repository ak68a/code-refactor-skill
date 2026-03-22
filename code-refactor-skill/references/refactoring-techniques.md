# Refactoring Techniques Reference

Complete catalog of refactoring techniques organized by category. Use these as the prescribed fixes when code smells are detected.

Based on content from [refactoring.guru/refactoring/techniques](https://refactoring.guru/refactoring/techniques).

---

## COMPOSING METHODS

Much of refactoring is devoted to correctly composing methods. Excessively long methods are the root of all evil — the vagaries of code inside them conceal execution logic and make the method extremely hard to understand and change. These techniques streamline methods, remove code duplication, and pave the way for future improvements.

### Extract Method

**What:** Turn a code fragment into a method whose name explains its purpose.

**When to use:** A method is too long, or a block of code needs a comment to explain what it does.

**How:**
1. Create a new method named after what the code *does* (not how)
2. Move the relevant code fragment to the new method
3. Find all variables used in the extracted code — pass as parameters or declare locally
4. Replace the original fragment with a call to the new method

**Fixes smells:** Long Method, Duplicate Code, Comments

---

### Inline Method

**What:** Replace a method call with the method's body, then delete the method.

**When to use:** The method body is as clear as the method name; the method is trivially simple; or the method is only used once and adds indirection without value.

**How:**
1. Verify the method isn't overridden in subclasses
2. Replace all calls with the method body
3. Delete the method

**Fixes smells:** Speculative Generality, Middle Man

---

### Extract Variable

**What:** Place the result of a complex expression (or its parts) in a temporary variable with a self-explanatory name.

**When to use:** An expression is hard to understand at a glance, or the same expression is repeated.

**How:**
1. Identify the complex expression
2. Assign it to a well-named local variable
3. Replace the expression with the variable

**Fixes smells:** Comments (complex expressions needing explanation)

---

### Inline Temp

**What:** Replace a temporary variable reference with the expression it was assigned.

**When to use:** The temp is assigned once and used once, adding no clarity. Often a prerequisite to other refactorings.

**How:**
1. Verify the variable is assigned only once
2. Replace all references with the right-hand side expression
3. Delete the variable declaration

**Fixes smells:** Supports other refactorings (Replace Temp with Query)

---

### Replace Temp with Query

**What:** Extract an expression into a method that returns the value. Replace all uses of the temp with calls to the method.

**When to use:** A temporary variable holds a result that could be computed by a method, especially when the same expression appears in multiple methods.

**How:**
1. Make sure the variable is assigned only once
2. Extract the expression into a new method
3. Replace the variable with a call to the new method
4. Remove the temp declaration

**Fixes smells:** Long Method (enables further Extract Method by removing temp dependencies)

---

### Split Temporary Variable

**What:** Use different variables for different assignments instead of reusing one temp for multiple purposes.

**When to use:** A temporary variable is assigned more than once (and it's not a loop counter or accumulator).

**How:**
1. Rename the first assignment's variable to reflect its specific purpose
2. Declare it as a new variable at the first assignment
3. Repeat for each subsequent reassignment — each gets its own variable
4. Each variable should be assigned exactly once

**Fixes smells:** Long Method (clarifies purpose of each value)

---

### Remove Assignments to Parameters

**What:** Use a local variable instead of assigning to a parameter.

**When to use:** A method reassigns a value to one of its parameters.

**How:**
1. Create a local variable and assign the parameter's value to it
2. Replace all subsequent uses of the parameter with the local variable
3. All assignments now target the local variable, not the parameter

**Fixes smells:** Confusing method behavior, unexpected side effects

---

### Replace Method with Method Object

**What:** Transform a long method into a separate class so that local variables become fields, allowing you to decompose the method.

**When to use:** Extract Method is blocked because the method has too many intertwined local variables.

**How:**
1. Create a new class named after the method
2. Add a field for each local variable and parameter
3. Create a constructor that accepts the original object and all method parameters
4. Move the method body into a `compute()` (or similar) method on the new class
5. Replace the original method with object creation + `compute()` call
6. Now you can freely Extract Method within the new class

**Fixes smells:** Long Method (when other decomposition techniques fail)

---

### Substitute Algorithm

**What:** Replace the body of a method with a new, clearer algorithm.

**When to use:** An existing algorithm is unnecessarily complex or can be replaced with a simpler, better approach.

**How:**
1. Write the new algorithm
2. Run tests against the new algorithm to verify identical behavior
3. Replace the old method body with the new one

**Fixes smells:** Duplicate Code (when consolidating similar methods), Long Method

---

## MOVING FEATURES BETWEEN OBJECTS

Even if you have distributed functionality among classes in a less-than-perfect way, there is still hope. These techniques show how to safely move functionality between classes, create new classes, and hide implementation details from public access.

### Move Method

**What:** Create a new method in the class that uses it most, then move the body from the old class.

**When to use:** A method uses features of another class more than its own (Feature Envy).

**How:**
1. Verify all features used by the method in its current class
2. Check subclasses/superclasses for overrides
3. Declare the method in the target class
4. Copy the body, adjusting references to the old class (pass as parameter if needed)
5. Turn the old method into a delegation to the new one, or remove it entirely

**Fixes smells:** Feature Envy, Shotgun Surgery, Parallel Inheritance Hierarchies, Divergent Change

---

### Move Field

**What:** Move a field from one class to the class that uses it most.

**When to use:** A field is used more by another class than the class it lives in.

**How:**
1. Create the field in the target class
2. Create getter/setter if needed
3. Redirect all references from the old field to the new location
4. Delete the old field

**Fixes smells:** Feature Envy, Shotgun Surgery, Parallel Inheritance Hierarchies

---

### Extract Class

**What:** Create a new class and move relevant fields and methods into it.

**When to use:** A class does the work of two (or more). Look for subsets of data and methods that go together.

**How:**
1. Identify the subset of fields and methods that form a coherent responsibility
2. Create a new class for that responsibility
3. Create a relationship between the old and new class
4. Move fields one at a time (Move Field), then methods (Move Method)
5. Review and reduce the interface of each class

**Fixes smells:** Large Class, Divergent Change, Data Clumps, Primitive Obsession, Temporary Field, Duplicate Code

---

### Inline Class

**What:** Move all features from a class into another class, then delete the empty class.

**When to use:** A class does almost nothing and isn't responsible for anything (Lazy Class).

**How:**
1. Identify the class that will absorb the features
2. Move all fields and methods to the absorbing class
3. Update all references
4. Delete the now-empty class

**Fixes smells:** Lazy Class, Shotgun Surgery, Middle Man

---

### Hide Delegate

**What:** Create methods on the server class that delegate to another object, hiding the delegate from the client.

**When to use:** A client calls `a.getB().doSomething()` — the client knows about the delegate's existence (Message Chains).

**How:**
1. For each method the client calls on the delegate, create a delegating method on the server
2. Change the client to call the server's methods instead
3. Remove the server's accessor for the delegate if no longer needed

**Fixes smells:** Message Chains, Inappropriate Intimacy

---

### Remove Middle Man

**What:** Make the client call the delegate directly, removing unnecessary forwarding methods.

**When to use:** A class has too many delegating methods and adds no value (Middle Man).

**How:**
1. Create a getter for the delegate on the server class
2. Replace calls to delegating methods with direct calls to the delegate
3. Delete the delegating methods

**Fixes smells:** Middle Man

---

### Introduce Foreign Method

**What:** Add a utility method to a client class, with an instance of the library class as its first parameter.

**When to use:** A library class doesn't have a method you need, and you can't modify the library.

**How:**
1. Create a method in the client class
2. Pass the library object as the first parameter
3. Implement the missing behavior
4. Add a comment marking it as a foreign method that should ideally be in the library

**Fixes smells:** Incomplete Library Class

---

### Introduce Local Extension

**What:** Create a new class (subclass or wrapper) that contains the missing methods, and make it inherit from or wrap the library class.

**When to use:** A library class needs several additional methods, and Introduce Foreign Method isn't enough.

**How:**
1. Create a new extension class as a subclass or wrapper
2. Add the missing methods
3. Replace uses of the library class with the extension where needed

**Fixes smells:** Incomplete Library Class

---

## ORGANIZING DATA

These techniques help with data handling, replacing primitives with rich class functionality and untangling class associations to make classes more portable and reusable.

### Change Value to Reference

**What:** Convert a value object (where copies are independent) into a reference object (where all point to a single instance).

**When to use:** Many identical instances of a class exist where one shared instance would be better (e.g., customers, orders).

**How:**
1. Use a factory method or registry to return the same object for the same key
2. Replace constructor calls with factory/registry calls
3. Ensure equality is based on identity, not value

---

### Change Reference to Value

**What:** Convert a reference object into a value object where copies are independent and compared by value.

**When to use:** A reference object is too small or short-lived to justify the complexity of lifecycle management.

**How:**
1. Make the object immutable (remove setters)
2. Implement value-based equality (equals/hashCode or equivalent)
3. Consider using a factory method

---

### Duplicate Observed Data

**What:** Copy domain data used by a GUI into a domain object, then set up an observer to synchronize them.

**When to use:** Domain data is stored in GUI classes and needs to be accessed by domain logic.

**How:**
1. Create a domain class for the data
2. Add an observer pattern between the GUI and domain class
3. Move logic from the GUI to the domain class

**Fixes smells:** Large Class (GUI classes doing domain work)

---

### Self Encapsulate Field

**What:** Access a field only through getter/setter methods, even within the class that owns it.

**When to use:** You want subclasses to be able to override how a field is accessed.

**How:**
1. Create getter and setter for the field
2. Replace all direct field references with getter/setter calls

---

### Replace Data Value with Object

**What:** Turn a data field into an object with its own behavior.

**When to use:** A data field has associated behavior or validation (phone number, money, date range).

**How:**
1. Create a class for the value
2. Move the field into the new class
3. Move related behavior into the new class
4. Replace the field in the original class with an instance of the new class

**Fixes smells:** Primitive Obsession, Data Clumps

---

### Replace Array with Object

**What:** Replace an array that contains diverse elements with an object that has named fields for each element.

**When to use:** An array holds different types of data in specific positions (e.g., `data[0]` is name, `data[1]` is age).

**How:**
1. Create a class with a field for each array element
2. Replace array access with field access
3. Delete the array

**Fixes smells:** Primitive Obsession

---

### Change Unidirectional Association to Bidirectional

**What:** Add a back-pointer so that both classes know about each other.

**When to use:** Two classes need to reference each other, but currently only one has a reference.

**How:**
1. Add a field for the reverse link in the other class
2. Decide which class owns the relationship
3. Update the setter on the non-owning side to also set the back-pointer

---

### Change Bidirectional Association to Unidirectional

**What:** Remove an unnecessary bidirectional link so that only one class references the other.

**When to use:** One class no longer needs the reference to the other, and the bidirectional link adds complexity.

**How:**
1. Verify the class that will lose the reference can still function without it
2. Remove the back-reference field
3. Replace any uses with explicit lookups or parameter passing

**Fixes smells:** Inappropriate Intimacy

---

### Encapsulate Field

**What:** Make a public field private and provide getter/setter access.

**When to use:** A class has public fields that are accessed directly by other classes.

**How:**
1. Create getter and setter
2. Make the field private
3. Replace all direct accesses with getter/setter calls

**Fixes smells:** Data Class

---

### Encapsulate Collection

**What:** Return a read-only view of a collection and provide add/remove methods instead of a setter.

**When to use:** A method returns a collection that clients can modify directly, bypassing the owning class's control.

**How:**
1. Add `add` and `remove` methods for collection elements
2. Return an unmodifiable copy or view from the getter
3. Remove the collection setter

**Fixes smells:** Data Class, Inappropriate Intimacy

---

### Replace Magic Number with Symbolic Constant

**What:** Replace a literal number with a named constant that explains its meaning.

**When to use:** Code contains numbers whose meaning isn't obvious from context.

**How:**
1. Declare a constant with a descriptive name
2. Replace all occurrences of the magic number with the constant

**Fixes smells:** Primitive Obsession

---

### Replace Type Code with Class

**What:** Replace a type code (int/string enum) with a class.

**When to use:** A class has a field with a type code that doesn't affect behavior but needs type safety.

**How:**
1. Create a new class for the type code
2. Use the new class's instances instead of raw type code values
3. Update comparisons to use the new class

**Fixes smells:** Primitive Obsession

---

### Replace Type Code with Subclasses

**What:** Create subclasses for each type code value.

**When to use:** A type code affects class behavior (used in conditionals to select behavior).

**How:**
1. Create a subclass for each type code value
2. Move type-specific behavior into overridden methods in each subclass
3. Remove the type code field and conditionals

**Fixes smells:** Primitive Obsession, Switch Statements

---

### Replace Type Code with State/Strategy

**What:** Create a state/strategy object instead of subclasses when the type code changes at runtime.

**When to use:** A type code affects behavior AND the type can change during the object's lifetime (can't use subclasses).

**How:**
1. Create an abstract state/strategy class with a subclass for each type code value
2. Move type-specific behavior to the state/strategy subclasses
3. The host class delegates to the state/strategy object
4. The type code setter swaps the state/strategy object

**Fixes smells:** Primitive Obsession, Switch Statements

---

### Replace Subclass with Fields

**What:** Replace subclasses that differ only in constant-returning methods with fields in the superclass.

**When to use:** Subclasses only differ in the values returned by certain methods — no behavioral difference.

**How:**
1. Add fields to the superclass for the varying values
2. Move the varying values into the constructor
3. Remove the subclasses

**Fixes smells:** Lazy Class, Speculative Generality

---

## SIMPLIFYING CONDITIONAL EXPRESSIONS

Conditionals tend to get more complicated in their logic over time. These techniques combat conditional complexity.

### Consolidate Conditional Expression

**What:** Combine a sequence of conditionals that return the same result into a single expression and extract it.

**When to use:** Multiple conditions lead to the same outcome.

**How:**
1. Merge the conditions using `&&` or `||`
2. Extract the combined condition into a well-named method

**Fixes smells:** Duplicate Code (conditional logic)

---

### Consolidate Duplicate Conditional Fragments

**What:** Move identical code that appears in all branches of a conditional outside of the conditional.

**When to use:** The same code runs in every branch of an `if/else` or `switch`.

**How:**
1. Identify the duplicated code in all branches
2. Move it before (if at start) or after (if at end) the conditional
3. If in the middle, extract a method for the surrounding logic

**Fixes smells:** Duplicate Code

---

### Decompose Conditional

**What:** Extract the condition, then-branch, and else-branch into separate well-named methods.

**When to use:** A complex conditional has long or hard-to-read conditions and branches.

**How:**
1. Extract the condition into a method (`isHoliday()`, `isOverdue()`)
2. Extract the then-branch into a method
3. Extract the else-branch into a method

**Fixes smells:** Long Method, Comments (explaining conditional logic)

---

### Replace Conditional with Polymorphism

**What:** Replace conditionals that select behavior based on type with polymorphism — move each branch into an overriding method on the appropriate subclass.

**When to use:** A switch/if selects behavior based on object type or type code.

**How:**
1. Create a subclass (or state/strategy class) for each condition
2. Create an abstract method on the parent
3. Move each branch body into the corresponding subclass's override
4. Delete the conditional

**Fixes smells:** Switch Statements, Long Method

---

### Remove Control Flag

**What:** Replace a boolean control flag variable with `break`, `continue`, or `return`.

**When to use:** A boolean variable acts as a control flag for a loop or series of conditions.

**How:**
1. Find the assignment that stops the loop/exits
2. Replace it with `break`, `continue`, or `return`
3. Remove the flag variable

---

### Replace Nested Conditional with Guard Clauses

**What:** Replace deep nesting with early returns for special/edge cases, leaving the main path unnested.

**When to use:** A method has deeply nested conditionals that make the normal flow hard to find.

**How:**
1. Isolate each special case and return early
2. The remaining code is the "normal" path, running at the top indentation level

**Fixes smells:** Long Method (deeply nested)

---

### Introduce Null Object

**What:** Instead of checking for null, use a special-case object that implements default/do-nothing behavior.

**When to use:** Null checks for the same object are scattered throughout the code.

**How:**
1. Create a subclass (or implementation) representing the null case
2. Give it default behavior for all methods
3. Replace null checks with the null object

**Fixes smells:** Temporary Field, Switch Statements (null-checking variants)

---

### Introduce Assertion

**What:** Replace assumptions about state with explicit assertion checks.

**When to use:** Code assumes a certain condition is true but doesn't verify it.

**How:**
1. Add an assertion that checks the assumed condition
2. Assertions should not change program behavior — they only verify invariants

**Fixes smells:** Comments (that describe required state)

---

## SIMPLIFYING METHOD CALLS

These techniques make method calls simpler and easier to understand, simplifying interfaces for interaction between classes.

### Add Parameter

**What:** Add a parameter to a method that needs more data from its caller.

**When to use:** A method needs additional information not available through its current parameters or its object.

**How:**
1. Add the parameter
2. Update all callers
3. Consider if Introduce Parameter Object or Preserve Whole Object would be better

---

### Remove Parameter

**What:** Remove a parameter that is no longer used by the method body.

**When to use:** A parameter is not used in the method. Don't keep it "just in case."

**How:**
1. Verify the parameter is unused in the method body and all overrides
2. Remove it from the signature
3. Update all callers

**Fixes smells:** Speculative Generality, Dead Code

---

### Rename Method

**What:** Change a method's name to better describe what it does.

**When to use:** The current name doesn't communicate the method's purpose.

**How:**
1. Choose a name that describes *what* the method does
2. Rename the method
3. Update all callers

**Fixes smells:** Alternative Classes with Different Interfaces, Comments

---

### Separate Query from Modifier

**What:** Split a method that returns a value AND changes state into two: one that returns a value (query) and one that changes state (command).

**When to use:** A method has side effects AND returns a value, making it unpredictable.

**How:**
1. Create a query method that returns the value without side effects
2. Create a command method that modifies state without returning a value
3. Replace callers: call the query when you need the value, the command when you need the side effect

---

### Parameterize Method

**What:** Combine similar methods that differ only by a value into a single method with a parameter.

**When to use:** Multiple methods do the same thing but with different hardcoded values.

**How:**
1. Create a single method with a parameter for the varying value
2. Replace calls to the specialized methods with calls to the parameterized one
3. Remove the specialized methods

**Fixes smells:** Duplicate Code

---

### Introduce Parameter Object

**What:** Replace a recurring group of parameters with an object.

**When to use:** The same group of parameters appears in multiple methods (Data Clumps).

**How:**
1. Create a class for the parameter group
2. Add the parameters as fields
3. Replace the parameter list with the new object in all methods

**Fixes smells:** Long Parameter List, Data Clumps, Primitive Obsession

---

### Preserve Whole Object

**What:** Pass the entire object instead of extracting several values from it and passing them individually.

**When to use:** Multiple values are pulled from one object and passed as separate parameters.

**How:**
1. Replace the individual parameters with the source object
2. Access the values inside the method via the object's interface

**Fixes smells:** Long Parameter List, Data Clumps, Feature Envy

---

### Remove Setting Method

**What:** Remove a setter for a field that should only be set during construction.

**When to use:** A field should be immutable after creation but has a public setter.

**How:**
1. Set the field's value only in the constructor
2. Remove the setter method
3. Make the field `final`/`readonly` if the language supports it

---

### Replace Parameter with Explicit Methods

**What:** Split a method that behaves differently based on a parameter value into separate methods.

**When to use:** A method has a flag or enum parameter that selects between completely different behaviors.

**How:**
1. Create a separate method for each parameter value
2. Replace callers with calls to the appropriate specific method
3. Remove the original method

**Fixes smells:** Switch Statements (hidden in parameter dispatch)

---

### Replace Parameter with Method Call

**What:** Instead of passing a computed value as a parameter, have the method compute it internally.

**When to use:** A parameter value can be obtained by calling a method on an object the callee already has access to.

**How:**
1. Remove the parameter
2. Add the computation inside the method body
3. Update all callers to stop passing the value

**Fixes smells:** Long Parameter List

---

### Hide Method

**What:** Reduce a method's visibility (make it private/protected) when it's not used by other classes.

**When to use:** A method is public but only used within its own class.

**How:**
1. Verify no external callers exist
2. Change the visibility to private or protected

**Fixes smells:** Data Class (after moving behavior in, hide now-internal methods)

---

### Replace Constructor with Factory Method

**What:** Replace a constructor with a factory method when creation logic is complex or needs to return different types.

**When to use:** Constructor does more than just setting fields; or you need to return different subtypes.

**How:**
1. Create a static factory method
2. Move constructor logic into the factory
3. Replace `new` calls with factory method calls

**Fixes smells:** Switch Statements (in constructors selecting types)

---

### Replace Error Code with Exception

**What:** Replace returned error codes with thrown exceptions.

**When to use:** A method returns a special value (like `-1`, `null`, or `false`) to indicate an error.

**How:**
1. Throw an appropriate exception instead of returning the error code
2. Update callers to use try/catch instead of checking return values

---

### Replace Exception with Test

**What:** Replace a try/catch with a conditional check before the operation.

**When to use:** An exception is used for flow control instead of error handling.

**How:**
1. Add a conditional check before the code that throws
2. Move the catch body into the else branch
3. Remove the try/catch

---

## DEALING WITH GENERALIZATION

Abstraction has its own group of refactoring techniques, primarily associated with moving functionality along the class inheritance hierarchy, creating new classes and interfaces, and replacing inheritance with delegation and vice versa.

### Pull Up Field

**What:** Move a field that exists in all subclasses up to the superclass.

**When to use:** Multiple subclasses have the same field.

**How:**
1. Verify the field is used the same way in all subclasses
2. Move it to the superclass
3. Remove it from subclasses

**Fixes smells:** Duplicate Code (in subclasses)

---

### Pull Up Method

**What:** Move identical methods from subclasses to the superclass.

**When to use:** Subclasses have methods with identical results.

**How:**
1. Verify the methods are identical (or make them identical first via Substitute Algorithm)
2. Move the method to the superclass
3. Remove the subclass copies

**Fixes smells:** Duplicate Code

---

### Pull Up Constructor Body

**What:** Move shared constructor logic from subclasses to a superclass constructor call.

**When to use:** Subclass constructors have mostly identical code.

**How:**
1. Create a superclass constructor
2. Move shared code to the superclass constructor
3. Call `super()` from each subclass constructor

**Fixes smells:** Duplicate Code

---

### Push Down Field

**What:** Move a field from the superclass to the subclass(es) that actually use it.

**When to use:** A field is used only by some subclasses, not all.

**How:**
1. Move the field to each subclass that uses it
2. Remove it from the superclass

**Fixes smells:** Refused Bequest, Speculative Generality

---

### Push Down Method

**What:** Move a method from the superclass to the subclass(es) that actually use it.

**When to use:** A method is relevant only to some subclasses.

**How:**
1. Move the method to each subclass that needs it
2. Remove it from the superclass

**Fixes smells:** Refused Bequest, Speculative Generality

---

### Extract Subclass

**What:** Create a subclass for features that are used only in certain cases.

**When to use:** A class has features that are used only some of the time.

**How:**
1. Create a subclass
2. Move the occasionally-used fields and methods to the subclass
3. Use a factory to create the right type

**Fixes smells:** Large Class

---

### Extract Superclass

**What:** Create a superclass and move common features from similar classes into it.

**When to use:** Two classes have common fields and methods.

**How:**
1. Create an abstract superclass
2. Pull up common fields, methods, and constructor body
3. Make the classes extend the superclass

**Fixes smells:** Duplicate Code, Alternative Classes with Different Interfaces

---

### Extract Interface

**What:** Create an interface from the methods that multiple classes have in common.

**When to use:** Multiple classes share a subset of methods; clients use only that subset.

**How:**
1. Declare an interface with the shared methods
2. Make the relevant classes implement the interface
3. Update client code to use the interface type

**Fixes smells:** Alternative Classes with Different Interfaces, Large Class

---

### Collapse Hierarchy

**What:** Merge a subclass into its superclass when they are nearly identical.

**When to use:** A subclass is barely different from its parent.

**How:**
1. Move all fields and methods from the subclass to the superclass (or vice versa)
2. Remove the empty class
3. Update references

**Fixes smells:** Lazy Class, Speculative Generality

---

### Form Template Method

**What:** Create a template method in the superclass that defines algorithm steps, letting subclasses override specific steps.

**When to use:** Subclasses have methods with similar structure but different details.

**How:**
1. Decompose each method into steps
2. Pull up the shared structure into a superclass method
3. Make the varying steps into abstract methods overridden by subclasses

**Fixes smells:** Duplicate Code (structural duplication across subclasses)

---

### Replace Inheritance with Delegation

**What:** Create a field for the parent class, delegate methods to it, and remove the inheritance.

**When to use:** A subclass uses only a fraction of the parent's interface (Refused Bequest), or inheritance was used for code reuse rather than a genuine "is-a" relationship.

**How:**
1. Create a field of the parent class type in the subclass
2. Change methods to delegate to the field
3. Remove the inheritance relationship

**Fixes smells:** Refused Bequest, Inappropriate Intimacy

---

### Replace Delegation with Inheritance

**What:** Make the delegating class a subclass of the delegate.

**When to use:** A class delegates many calls to another class and has the same interface — it's really a subtype.

**How:**
1. Make the class extend the delegate class
2. Remove the delegate field
3. Remove simple delegation methods (they're now inherited)

**Fixes smells:** Middle Man, Inappropriate Intimacy (when the relationship is genuinely "is-a")

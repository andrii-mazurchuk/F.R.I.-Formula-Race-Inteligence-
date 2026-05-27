# Analytical vs. Design Class Diagrams

## Core Conceptual Distinction

**Analytical diagram** answers: *what does the domain contain?*

It models real-world business entities, their relationships, and core responsibilities. It is language-agnostic and implementation-free — no concrete types, no collection classes, no enumerations as formal constructs. Its purpose is to capture the correctness of the domain model and validate it against business requirements. A non-technical stakeholder should be able to read it.

**Design diagram** answers: *how will it be built?*

It takes the analytical model and adds all the decisions needed to actually write code: concrete types, collection classes, full method signatures, enumerations as proper classes with values, stereotypes, access modifiers, and any structural changes that emerged from dynamic analysis (use cases, state machines, activity diagrams). It is tied to a specific target language and directly reflects implementation decisions.

---

## How to Build an Analytical Diagram

1. **Identify domain entities** — find the nouns in the requirements. Each real-world concept that has identity and attributes becomes a class.
2. **Define attributes loosely** — list what each entity needs to store. Do not assign concrete types yet. `name`, `price`, `date` are fine at this stage.
3. **Define associations** — map how entities relate to each other: which ones know about which others, what the multiplicity is (one-to-many, optional, mandatory).
4. **Define inheritance** — if entities share a common nature, model generalization. Reflect the real-world taxonomy, not implementation convenience.
5. **Define operations conceptually** — list what each class is responsible for doing. Method names and rough parameters are enough; no return types or typed parameter lists required.
6. **Add key constraints** — unique identifiers, mandatory fields, business rules (expressed as notes or OCL constraints, not implementation constructs).
7. **Use overlapping/disjoint/complete/incomplete generalization markers** where the domain logic requires it (e.g., an entity can belong to multiple subtypes simultaneously vs. exactly one).
8. **Do not introduce**: enumerations as formal classes, collection types (`List<>`, `Set<>`), language-specific types (`int`, `boolean`, `LocalDate`), or stereotypes like `<<abstract>>`.

The test for correctness: every class, attribute, and relationship should map to something a domain expert recognizes as real. Nothing on the diagram should require knowledge of how software works.

---

## How to Build a Design Diagram

Start from the analytical diagram and apply the following transformations:

### 1. Assign Concrete Types to All Attributes
Replace vague attribute names with typed declarations matching the target language:
- Text fields → `String`
- Flags → `boolean`
- Numbers → `int`, `double`, `long`
- Dates and times → language-specific date types (e.g., `LocalDate`, `LocalDateTime`)
- Collections → explicit generic types (e.g., `List<String>`, `Set<Entity>`)
- Optional values → explicitly marked (e.g., `[0..1]` or nullable type)

### 2. Formalize Enumerations
Any set of fixed categorical values that appeared as text notes, floating labels, or simple string attributes in the analytical diagram becomes a formal `<<enumeration>>` class with its values listed as literals. Each enumeration is a first-class element of the diagram, not a comment.

### 3. Complete Method Signatures
Every operation gets:
- Full parameter list with names and types
- Return type
- Visibility modifier if relevant

Vague signatures like `process(data)` become `process(data: List<InputRecord>): ProcessResult`.

### 4. Revisit Inheritance — Restructure for Implementation
Inheritance hierarchies that are clean in the domain may be problematic to implement. Common design-phase restructuring decisions:
- **Collapse overlapping generalization into an enum flag** — if subtypes can co-exist on the same instance (e.g., an entity can simultaneously belong to multiple conceptual categories), inheritance breaks. Replace with an enum attribute or a list of enum values on the parent class, and flatten the subclass attributes up into the parent.
- **Keep inheritance only where structural differences justify it** — if subtypes truly differ in attributes and behavior, inheritance stays.
- **Extract shared behavior into abstract classes or interfaces** — formalize with `<<abstract>>` stereotype.

### 5. Integrate Dynamic Analysis Results
After running through use cases, state machines, and sequence diagrams, new requirements emerge that modify the class structure:
- **New methods discovered** — operations that are needed to drive a state machine transition or fulfill a use case step but were not identified in analysis.
- **Method signatures corrected** — an operation that accepted a single value may need to accept a collection; a parameter type may need to be more specific.
- **New attributes discovered** — fields needed to track state, store history, or carry additional context that only becomes visible when walking through dynamic scenarios.
- **New status/state fields** — if an entity has a lifecycle (a state machine), its current state must be stored as an attribute, typed as a formal enumeration.

### 6. Add Implementation-Driven Attributes
Some attributes have no analytical justification but are required for implementation:
- Unique identifiers / surrogate keys for persistence
- Reference attributes that mirror associations (holding a typed reference to a related object rather than just an association line)
- Technical constraints like minimum/maximum values expressed as field initializers

### 7. Apply Stereotypes
Mark structural roles explicitly:
- `<<abstract>>` — class that cannot be instantiated
- `<<enumeration>>` — enumerated type
- `<<interface>>` — if applicable
- `<<dynamic>>` or other project-specific stereotypes as needed

---

## Side-by-Side Comparison

| Dimension | Analytical | Design |
|---|---|---|
| **Primary question** | What exists in the domain? | How will it be coded? |
| **Audience** | Domain experts + developers | Developers only |
| **Attribute types** | None or natural-language labels | Concrete language-specific types |
| **Collections** | Implicit in multiplicity | Explicit generic types (`List<X>`) |
| **Enumerations** | Text notes or free-form labels | Formal `<<enumeration>>` classes |
| **Method signatures** | Name + rough parameters | Full typed signatures with return types |
| **Inheritance** | Reflects domain taxonomy | Optimized for implementation constraints |
| **Dynamic analysis** | Not reflected | Fully integrated |
| **Stereotypes** | Minimal or none | `<<abstract>>`, `<<enumeration>>`, etc. |
| **Implementation artifacts** | Absent | Present (IDs, state fields, technical refs) |

---

## When to Use Each

Use the **analytical diagram** when:
- Discussing requirements with stakeholders
- Validating that the model covers all business entities and rules
- Early-stage design review before any technology is chosen
- Teaching domain structure to a new team member

Use the **design diagram** when:
- Writing actual code
- Reviewing that implementation matches intent
- Conducting dynamic analysis (walking through use cases or state machines against the model)
- Handing off to developers who will implement classes directly from the diagram

---

## Key Principle

The analytical diagram is the **contract with the business**.
The design diagram is the **contract with the compiler**.

Everything in the analytical diagram should survive a technology swap. Nothing in the design diagram should surprise the person writing the code.

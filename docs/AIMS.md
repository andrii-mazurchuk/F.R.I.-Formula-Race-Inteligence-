# AIMS — Attribute & Implementation Model Standard

This file is a standalone implementation guide. It contains no references to any specific project domain.
All code examples use generic placeholder names. An agent reading this file can apply every pattern
without seeing any source files from the project.

---

# Part I — Attributes & Class Structure

---

## 1. Field Declarations

All instance fields are `private`. No package-private or protected instance fields exist — every
field is accessed exclusively through a getter and setter.

Collections that are used as backing stores must be initialized inline at the field declaration so
they are never null before the constructor runs:

```java
private Set<String> tags = new TreeSet<>();
private List<String> notes = new ArrayList<>();
private Set<Link> links = new HashSet<>();
```

Scalar fields and object-reference fields are declared without initialization. They receive their
value through the setter called inside the constructor:

```java
private String requiredText;
private int numericField;
private SubObject requiredObject;
private LocalDate optionalDate;
```

Static (class-level) fields are also `private` and always initialized at declaration:

```java
private static int maxAllowed = 100;
```

---

## 2. Attribute Types

There are six attribute types. Each type determines the backing field, the getter return type, and
the setter behavior. Choose the type based on the semantics of the data, not on convenience.

---

### Required scalar / string

Used when a field must always have a value. Null or blank is never a valid state.

**Backing field:** raw type (`int`, `String`, etc.).  
**Getter:** returns the raw type directly.  
**Setter:** rejects null (and blank for strings) with a red console error and returns without assigning.

```java
private String requiredText;

public String getRequiredText() {
    return requiredText;
}

public void setRequiredText(String requiredText) {
    if (requiredText == null || requiredText.isBlank()) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Required text cannot be blank!").print();
        return;
    }
    this.requiredText = requiredText;
}
```

---

### Required object (complex attribute)

Used when a field holds a reference to another object that must always be present.

**Backing field:** raw reference type.  
**Getter:** returns the raw reference.  
**Setter:** rejects null with a red console error and returns without assigning.

```java
private SubObject requiredObject;

public SubObject getRequiredObject() {
    return requiredObject;
}

public void setRequiredObject(SubObject requiredObject) {
    if (requiredObject == null) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Required object cannot be null!").print();
        return;
    }
    this.requiredObject = requiredObject;
}
```

---

### Optional (nullable)

Used when a field may legitimately have no value — "not set yet" or "not applicable" are valid states.

**Backing field:** raw type (never `Optional<T>`). Null in the backing field means absent.  
**Getter:** returns `Optional.ofNullable(field)`.  
**Setter:** accepts null silently (null means "clear the value"). Any range or cross-field
constraints inside the setter are guarded with a null check first.

```java
private LocalDate optionalDate;   // null means not set

public Optional<LocalDate> getOptionalDate() {
    return Optional.ofNullable(optionalDate);
}

public void setOptionalDate(LocalDate optionalDate) {
    if (optionalDate != null && /* range or cross-field check */) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Date is out of the allowed range!").print();
        return;
    }
    this.optionalDate = optionalDate;   // null accepted — clears the field
}
```

**Rule:** Never store `Optional` as a backing field. The `Optional` wrapper exists only on the
getter return type.

---

### Repeating + unique (ordered set)

Used when a field holds multiple values, duplicates must be rejected, and natural sort order is
needed during iteration (e.g. years, ranked identifiers).

**Backing field:** `TreeSet<T>` — enforces uniqueness and keeps elements sorted at storage time.  
**Getter:** returns `Collections.unmodifiableSet(field)`.  
**Three operations required:** bulk setter (delegates to adder), single-item adder (holds all
validation), single-item remover (no validation needed).

```java
private Set<Integer> tags = new TreeSet<>();

public Set<Integer> getTags() {
    return Collections.unmodifiableSet(tags);
}

public void setTags(List<Integer> tags) {
    this.tags = new TreeSet<>();
    for (Integer tag : tags) {
        addToTags(tag);         // all validation lives here
    }
}

public void addToTags(int tag) {
    if (/* range or cross-field check */) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Tag value is invalid!").print();
        return;
    }
    if (!tags.add(tag)) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Tag " + tag + " is already present!").print();
    }
}

public void removeFromTags(int tag) {
    tags.remove(Integer.valueOf(tag));
}
```

Use `HashSet<T>` instead of `TreeSet<T>` when uniqueness matters but iteration order does not.

---

### Repeating + non-unique (ordered list)

Used when a field holds multiple values and duplicates are intentionally allowed (e.g. a list of
names, log entries, ordered items with possible repetition).

**Backing field:** `ArrayList<T>`.  
**Getter:** returns `Collections.unmodifiableList(field)`.  
Same three-operation pattern as above; no duplicate guard in the adder.

```java
private List<String> notes = new ArrayList<>();

public List<String> getNotes() {
    return Collections.unmodifiableList(notes);
}

public void setNotes(List<String> notes) {
    this.notes = new ArrayList<>();
    for (String note : notes) {
        addToNotes(note);
    }
}

public void addToNotes(String note) {
    if (note == null || note.isBlank()) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Note cannot be blank!").print();
        return;
    }
    this.notes.add(note);
}

public void removeFromNotes(String note) {
    this.notes.remove(note);
}
```

---

### Derived (computed)

Used when a value is fully determined by other fields and storing it separately would create
redundancy or risk inconsistency.

**Backing field:** none.  
**Getter:** computes and returns the value at call time.  
**Setter:** none — computed attributes are read-only.

```java
public int getComputedAge() {
    return LocalDate.now().getYear() - getStartYear();
}
```

---

### Class (static) attribute

Used when a value is shared across all instances of a class (a global cap, a counter, a default).

**Backing field:** `private static`, initialized at declaration.  
**Getter:** `public static`.  
**Setter:** `public static`. Must validate the new value both in isolation and against existing
instance state — the setter cannot leave any already-existing instance in an invalid state.

```java
private static int maxAllowed = 100;

public static int getMaxAllowed() {
    return maxAllowed;
}

public static void setMaxAllowed(int maxAllowed) {
    if (maxAllowed <= 0) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Max allowed must be positive!").print();
        return;
    }
    // guard: new cap must not invalidate any existing instance
    int currentHighest = /* query all existing instances for the relevant field */.max().orElse(0);
    if (currentHighest > maxAllowed) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Cannot lower cap below current highest value (" + currentHighest + ")!").print();
        return;
    }
    Entity.maxAllowed = maxAllowed;
}
```

---

## 3. Constructors

Constructors are flat sequences of setter calls. No logic, no try-catch, no conditional branching
inside a constructor.

When two overloads differ only by one optional field, each overload calls setters independently.
The shorter overload does **not** delegate to the longer one — independent setter sequences avoid
ordering-sensitive delegation bugs.

```java
// Overload without optional field
public Entity(String requiredText, int numericField, SubObject requiredObject) {
    setRequiredText(requiredText);
    setNumericField(numericField);
    setRequiredObject(requiredObject);
}

// Overload with optional field — does NOT call the overload above
public Entity(String requiredText, int numericField, SubObject requiredObject, LocalDate optionalDate) {
    setRequiredText(requiredText);
    setNumericField(numericField);
    setRequiredObject(requiredObject);
    setOptionalDate(optionalDate);
}
```

When a field's setter reads another field during cross-field validation, the authoritative field
must be set first. Example: if `setOptionalDate()` reads `getStartYear()` to validate that the
date is not before the start year, then `setStartYear()` must appear before `setOptionalDate()`
in every constructor overload.

---

## 4. Validation

### Structure

All validation lives inside setters. Constructors never contain checks. When a bulk setter and a
single-item adder both exist for the same collection, every validation rule lives only in the adder
— the bulk setter calls the adder in a loop. There is exactly one place per field where the rule is
enforced.

### Pattern

Check the invalid condition first, emit a red error, return early. Assignment only happens on the
happy path at the end:

```java
public void setField(Type value) {
    if (/* invalid condition */) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Descriptive error message!").print();
        return;
    }
    this.field = value;
}
```

### Constraint taxonomy

| Constraint type | Description | Where it lives |
|---|---|---|
| Null / blank | Field must not be null; string must not be blank | Setter of the field |
| Numeric range | Value must fall within a fixed or dynamic range | Setter of the field |
| Date range | Date must fall within a fixed or dynamic window | Setter of the field |
| Cross-field | Field's valid range depends on another field's value | Setter of the dependent field; reads the authoritative field via its getter |
| Global uniqueness | Value must be unique across all instances | Setter; queries all existing instances |
| Local uniqueness | Value must be unique within this object's collection | Adder; relies on `Set.add()` returning false for duplicates |
| Class-level integrity | Changing a static field must not invalidate any existing instance | Static setter; queries all instances before assigning |

### On failed validation

The field keeps its current value — the Java default for a newly constructed object, or the last
valid value for an existing one. No exception is thrown. The error is printed to console and the
setter returns silently.

---

## 5. Console Output

Two output channels exist, used for different purposes.

**Domain setters** emit errors only, via `ConsoleColorBuilder` with `TextColor.RED`. The call is
made directly inside the setter; no extra wrapping happens at the call site.

**Demo / showcase code (`Main`)** uses four static helpers:

| Helper | Color | Purpose |
|---|---|---|
| `header(title)` | CYAN | One headline per demo section |
| `testHeader(n, desc)` | YELLOW | Each validation / restriction test case |
| `pass(msg)` | GREEN | Closing confirmation that state is as expected |
| `info(msg)` | plain stdout | Data lines within a section |

All output is flush-left. Sub-items inside `info()` may use a 2-space indent. Error messages
printed by setters are never re-indented at the call site.

---

## 6. Getters — Return Type Summary

| Attribute type | Return type |
|---|---|
| Required scalar / string | Raw type |
| Required object | Raw reference type |
| Optional | `Optional.ofNullable(field)` |
| Repeating + unique | `Collections.unmodifiableSet(field)` |
| Repeating + non-unique | `Collections.unmodifiableList(field)` |
| Derived | Computed value, same type as what it represents |
| Static | Raw type (static method) |

No getter ever returns a mutable reference to a collection field.

---

## 7. `toString()`

Override `toString()` in every domain class. Include all fields that identify or characterize the
instance. Format: `ClassName{field=value, field=value, ...}`. Null optional fields appear as `null`
— this is acceptable and informative in debug output.

---

---

# Part II — Relations

---

## Identifying Which Relation to Use

Before writing any code, answer these questions about the two classes in the model:

```
1. Does the connection between ClassA and ClassB carry its own data attributes?
   YES → use Relation 2 (Association Class)
   NO  → continue

2. Can an instance of ClassB exist independently of ClassA?
   NO (ClassB is meaningless without ClassA, and deleting ClassA must delete ClassB)
        → use Relation 3 (Composition)
        → additionally: do you need to look up ClassB instances by a key without iterating?
              YES → also apply Relation 4 (Qualified Association) on top of Composition
   YES → continue

3. Do ClassA and ClassB simply need to navigate to each other, with no data on the link
   and no ownership?
   YES → use Relation 1 (Simple Bidirectional Association)
```

---

## Collection Type Decision Guide

Every relation stores references in a collection on one or both sides. Pick the type before
writing any field declaration.

| Requirement | Collection type | Reason |
|---|---|---|
| Uniqueness + natural sort order needed at storage time | `TreeSet<T>` | Sorted red-black tree; iteration is always ordered. Use when you display or process the set in sorted order and want that for free. |
| Uniqueness only; order applied at query time in the getter | `HashSet<T>` | O(1) add/remove/contains. Sort in the getter with `.stream().sorted(...)` when needed. Preferred default for relation collections. |
| Key-based lookup + natural key ordering during iteration | `TreeMap<K, V>` | O(log n) get; iteration in key order. Use for qualified associations where the qualifier is a numeric ID or comparable key. |
| Key-based lookup only; iteration order does not matter | `HashMap<K, V>` | O(1) get. Use when only `get(key)` is needed and iteration order is irrelevant. |
| Ordered by insertion; duplicates allowed | `ArrayList<T>` | Use for repeating non-unique attributes (see Part I). Not used as a relation backing store. |

**Default for relation collections:** `HashSet<T>` unless a specific ordering or lookup requirement
dictates otherwise.

---

## Relation 1 — Simple Bidirectional Association

### When to use

Apply this relation when:
- ClassA needs to navigate to ClassB and ClassB needs to navigate back to ClassA.
- The connection carries no attributes of its own — it is only "A is linked to B."
- Neither class owns the other (no cascade deletion).
- The multiplicity is one-to-one or one-to-optional-one.

If the connection needs its own data → use Relation 2 instead.  
If one side owns and creates the other → use Relation 3 instead.

### What it is built around

Each class holds **one private field** that is a direct reference to the other class. There is no
collection and no intermediate object.

```java
// ClassA
private ClassB b;

// ClassB
private ClassA a;
```

### Identifying fields

| Side | Field type | Nullable? |
|---|---|---|
| ClassA | `ClassB b` | Required: no. Optional: yes, returns `Optional<ClassB>`. |
| ClassB | `ClassA a` | Required: no. Optional: yes, returns `Optional<ClassA>`. |

### API required

| Class | Method | Visibility | Purpose |
|---|---|---|---|
| ClassA | `getB()` | `public` | Returns the reference to ClassB |
| ClassB | `getA()` | `public` | Returns the reference to ClassA |
| Owner side | `link(ClassA a, ClassB b)` or `setB(ClassB b)` | `public` | Sets both sides atomically |
| Either | `dissolve()` | `public` | Nulls both sides symmetrically |

### Invariant

At all times: if `a.getB() == b` then `b.getA() == a`. Both sides are always consistent.
Never set one reference without immediately setting the other.

One side is designated the **owner** — the side whose setter drives creation of the link. The other
side registers passively. External code always goes through the owner side to establish or dissolve
the link.

### Dissolution

```
caller → a.dissolve()
            ClassB old = this.b
            this.b = null
            old.a = null          // set directly or via package-private setter
```

---

## Relation 2 — Association Class (Attribute Relation)

### When to use

Apply this relation when:
- ClassA and ClassB are connected, and **the connection itself has data attributes** that describe
  how or under what conditions A and B are related.
- The same ClassA instance can be linked to many ClassB instances, and the same ClassB instance
  can be linked to many ClassA instances (many-to-many).
- Each unique pair (ClassA instance, ClassB instance) must have exactly one Link object.

Trigger question: *"To describe this connection completely, do I need fields beyond just the
references to the two ends?"* If yes, this is an association class.

### What it is built around

Three classes participate:
- **ClassA** — one end of the relation; holds a `Set<Link>`.
- **ClassB** — the other end; holds a `Set<Link>`.
- **Link** — the association class; holds a reference to ClassA (`endA`), a reference to ClassB
  (`endB`), and any number of additional attribute fields.

```java
// ClassA
private Set<Link> links = new HashSet<>();

// ClassB
private Set<Link> links = new HashSet<>();

// Link
private ClassA endA;
private ClassB endB;
private SomeType attribute1;
private AnotherType attribute2;
// ... more attributes as needed
```

`HashSet` is used because insertion order is irrelevant. Sorting is applied in the getter at query
time, not at storage time. The sort criterion is domain-specific and can differ between the two end
classes.

### Identifying fields

| Class | Field | Purpose |
|---|---|---|
| ClassA | `Set<Link> links` | All links involving this ClassA instance |
| ClassB | `Set<Link> links` | All links involving this ClassB instance |
| Link | `ClassA endA` | Reference to one end — set once in constructor, immutable |
| Link | `ClassB endB` | Reference to the other end — set once in constructor, immutable |
| Link | additional fields | The data that makes this connection meaningful |

### API required

**On ClassA and ClassB (identical structure on both sides):**

| Method | Visibility | Purpose |
|---|---|---|
| `addLink(ClassB endB, ...attributes)` | `public` | Entry point — creates a new `Link` object. Never called with a pre-built Link. |
| `addLink(Link link)` | `protected` | Called by the Link constructor to register itself. Never called by external code. |
| `removeLink(ClassB endB)` | `public` | Finds the matching Link and calls `link.destroyAssociation()`. |
| `removeLink(Link link)` | `protected` | Called by `destroyAssociation()` to clean up the set. Never called directly. |
| `getLinks()` | `public` | Returns an unmodifiable sorted list. Sort by whichever attribute is most relevant on this side. |

**On Link:**

| Method | Visibility | Purpose |
|---|---|---|
| constructor | `public` | Validates all fields; at the very end (after all checks pass) calls `endA.addLink(this)` and `endB.addLink(this)`. |
| `destroyAssociation()` | `public` | Calls `endA.removeLink(this)` and `endB.removeLink(this)`, then nulls both references. |
| `getEndA()` / `getEndB()` | `public` | Plain getters. No setters — endpoints are immutable after construction. |
| setters for attribute fields | `public` | Validate and assign individual attribute fields post-construction. |

### Creation flow

```
caller → classA.addLink(classB, attr1, attr2, ...)
              └→ new Link(classA, classB, attr1, attr2, ...)
                      validates all attribute fields
                      validates cross-field constraints between attributes
                      this.endA = classA
                      this.endB = classB
                      classA.addLink(this)    ← protected
                      classB.addLink(this)    ← protected
```

The Link constructor is the **single validation gate** for all attributes, including constraints
that span multiple fields. All cross-attribute rules are checked here, not in individual setters
(because individual setters cannot see the full picture of the link at construction time).

### Destruction flow

```
caller → classA.removeLink(classB)
              iterates classA.links, finds Link l where l.getEndB() == classB
              └→ l.destroyAssociation()
                      classA.removeLink(this)    ← protected
                      classB.removeLink(this)    ← protected
                      this.endA = null
                      this.endB = null
```

### `equals` and `hashCode` — mandatory

The Link class must override both. Identity is the pair of endpoints, not Java object identity.
This is required so `HashSet.add()` correctly detects a duplicate link for the same pair:

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Link)) return false;
    Link that = (Link) o;
    return Objects.equals(endA, that.endA) && Objects.equals(endB, that.endB);
}

@Override
public int hashCode() {
    return Objects.hash(endA, endB);
}
```

### Ordered retrieval

The backing `HashSet` is unordered. Apply sort in the getter, not in the backing store. Each end
class can sort by a different criterion that is meaningful from its perspective:

```java
// ClassA side — sort by some attribute of endB or of the link itself
public List<Link> getLinks() {
    return links.stream()
            .sorted(Comparator.comparing(l -> l.getSomeAttribute()))
            .collect(Collectors.toUnmodifiableList());
}

// ClassB side — sort by a different attribute
public List<Link> getLinks() {
    return links.stream()
            .sorted(Comparator.comparingInt(l -> l.getAnotherAttribute()))
            .collect(Collectors.toUnmodifiableList());
}
```

### Snapshot when iterating for removal

When searching the `links` set to find and remove a specific link, iterate over a snapshot copy to
avoid `ConcurrentModificationException`:

```java
public void removeLink(ClassB endB) {
    for (Link l : new HashSet<>(links)) {
        if (Objects.equals(l.getEndB(), endB)) {
            l.destroyAssociation();
            break;
        }
    }
}
```

---

## Relation 3 — Composition

### When to use

Apply this relation when:
- A Part object is **owned entirely** by a Whole object. The Part was created for the Whole and
  cannot meaningfully exist without it.
- A Part belongs to **exactly one** Whole for its entire lifetime.
- Deleting the Whole must automatically delete all its Parts.
- External code must not be able to create a Part independently.

Trigger questions:
- *"Does it make sense for this Part to exist without its Whole?"* → If no, use Composition.
- *"If I delete the Whole, what happens to the Parts?"* → If they should also be deleted, use Composition.

If Parts can be moved between Wholes or exist standalone → use a regular bidirectional association instead.

### What it is built around

**Whole** holds a collection of Parts. The choice of collection type depends on whether lookup by
key is also needed:

```java
// Whole — when no key lookup is needed
private Set<Part> parts = new HashSet<>();

// Whole — when key lookup is needed (also a Qualified Association, see Relation 4)
private TreeMap<KeyType, Part> parts = new TreeMap<>();
```

**Part** holds a single back-reference to its Whole:

```java
// Part
private Whole whole;
```

### Constructor visibility — critical rule

The **Part constructor is package-private** (no access modifier). External code can never call
`new Part(...)` directly. The only way to create a Part is through the Whole's factory method:

```java
// Part constructor — package-private
Part(int id, String data, Whole whole) {
    // validation
    this.whole = whole;
    whole.addPart(this);    // registers with the whole
}

// Whole factory — the only public creation entry point
public Part createPart(int id, String data) {
    if (/* duplicate check */) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Part already exists!").print();
        return null;
    }
    return new Part(id, data, this);
}
```

### API required

**On the Whole:**

| Method | Visibility | Purpose |
|---|---|---|
| `createPart(...)` | `public` | Factory method — the only public way to create a Part |
| `addPart(Part)` | `protected` | Called by the Part constructor; never by external code |
| `removePart(identifier)` | `public` | Public removal by ID or natural key; delegates to `part.destroy()` |
| `removePart(Part)` | `protected` | Called back by `part.destroy()` to clean the collection |
| `getParts()` | `public` | Returns a sorted unmodifiable view |
| `destroy()` | `public` | Cascades destruction to all Parts, then removes self |

**On the Part:**

| Method | Visibility | Purpose |
|---|---|---|
| constructor | package-private | Validates, registers with Whole |
| `getWhole()` | `public` | Returns back-reference; null after `destroy()` |
| `destroy()` | `public` | Calls `whole.removePart(this)`, nulls back-reference |

### Destruction flow — single Part

```
caller → whole.removePart(id)
              finds Part p with matching identifier
              └→ p.destroy()
                      whole.removePart(p)    ← protected, cleans the collection
                      this.whole = null
```

### Cascade destruction — Whole

```
caller → whole.destroy()
              for each part in new HashSet<>(parts):    ← snapshot — avoids ConcurrentModificationException
                  part.destroy()
              // parts collection is now empty
```

**Critical:** always iterate over a snapshot copy of the collection during cascade destruction.
Each `part.destroy()` call modifies the live collection. Iterating the live collection while
modifying it throws `ConcurrentModificationException`.

### Invariant

After `part.destroy()` completes: `part.getWhole() == null` and the Part is no longer returned by
`whole.getParts()`. Both sides are clean simultaneously.

After `whole.destroy()` completes: every Part that belonged to it has `getWhole() == null`.

---

## Relation 4 — Qualified Association

### When to use

Apply this relation when:
- The Whole holds a collection of Parts (or ClassA holds a collection of ClassB), **and** you need
  to navigate directly to one specific Part by a key value without iterating the whole collection.
- The key is a stable, unique identifier within the scope of the Whole — a number, a code, a name.

Trigger question: *"Will callers ever need to ask for a specific item by ID?"* → If yes, use a map
as the backing store and expose a qualified getter.

This relation is almost always combined with Composition (Relation 3). The composition rules
(package-private constructor, factory method, cascade destruction) still apply in full.

### What it is built around

The Whole's collection field becomes a **map** keyed by the qualifier:

```java
// Whole — qualified association backing store
private TreeMap<KeyType, Part> parts = new TreeMap<>();
//         ^qualifier type   ^part type
```

Use `TreeMap` when iteration order by key matters (numbers, dates, ranked IDs).  
Use `HashMap` when only direct lookup is needed and iteration order is irrelevant.

The Part holds no extra field for the qualifier — the qualifier is already a natural attribute of
the Part (its ID, its number). The map key is derived from that attribute.

### API required (additions on top of Composition)

| Method | Visibility | Purpose |
|---|---|---|
| `getPart(KeyType qualifier)` | `public` | Returns `Optional<Part>` — qualified navigation by key. `Optional` because the key may not exist. |
| `getParts()` | `public` | Returns `Collections.unmodifiableMap(parts)` — full map; caller can iterate entries in key order. |

```java
// Qualified single-item getter
public Optional<Part> getPart(KeyType qualifier) {
    return Optional.ofNullable(parts.get(qualifier));
}

// Full map view
public Map<KeyType, Part> getParts() {
    return Collections.unmodifiableMap(parts);
}
```

Internal `addPart` and `removePart` use `map.put` and `map.remove` instead of `set.add` and
`set.remove`:

```java
protected void addPart(Part part) {
    if (parts.containsKey(part.getKey())) {
        ConsoleColorBuilder.create().withColor(ConsoleColorBuilder.TextColor.RED)
                .withText("Part with key " + part.getKey() + " already exists!").print();
        return;
    }
    parts.put(part.getKey(), part);
}

protected void removePart(Part part) {
    parts.remove(part.getKey());
}
```

### Relationship to Composition

Qualified Association is a **storage decision**, not a separate lifecycle contract. It answers
"how do I look up a Part?" Composition answers "who owns this Part and what happens when the owner
is deleted?" When both apply — the Part is owned, AND lookup by key is needed — implement all of
Composition's lifecycle rules (package-private constructor, factory, cascade `destroy()`) and
replace the `Set` with the appropriate `Map` type.

---

---

# Part III — Visibility Rules

Source reference: MP02 (`RaceResult`, `Driver`, `Race`), MP03 (`RaceRegistration`, `RacingDriver`,
`Session`, `VehicleEntry`)

---

## When to Use Each Access Modifier for Methods and Constructors

Java has four levels. Only three matter for this standard:

| Modifier | Accessible from |
|---|---|
| `public` | Everywhere |
| `protected` | Same package + subclasses in any package |
| *(none — package-private)* | Same package only |
| `private` | Same class only |

### Rule: prefer `protected` over package-private for infrastructure methods

Any method or constructor that is internal plumbing (not part of the external API, called only by
closely related classes) should be `protected`, not package-private.

**Reason:** package-private silently prevents subclasses in other packages from accessing the
method. When the codebase grows and a subclass is placed in a different package, package-private
causes a compile error that requires a visibility change. `protected` costs nothing extra upfront
and handles subclass access automatically.

---

## Where Protected Visibility Applies in These Patterns

### Abstract base class constructors

An abstract class cannot be instantiated directly, so its constructor only ever runs when a
subclass calls `super(...)`. The constructor must be `protected`:

```java
public abstract class Base {
    protected Base(String name) {   // protected — only subclasses call this
        setName(name);
    }
}
```

Package-private here would still work within the same package, but `protected` is correct because
it explicitly signals intent and allows subclasses in other packages.

### Relation infrastructure methods (Composition, Association Class)

Any method whose sole purpose is to register or unregister an object on one side of a relation —
and which is never called by arbitrary external code — must be `protected`:

```java
// On the Whole (Composition)
protected void addPart(Part part) { ... }      // called only by Part constructor
protected void removePart(Part part) { ... }   // called only by Part.destroy()

// On end-classes (Association Class)
protected void addLink(Link link) { ... }      // called only by Link constructor
protected void removeLink(Link link) { ... }   // called only by Link.destroyAssociation()
```

Making these `public` would let external code manually manipulate the relation collection and bypass
invariants. Making them package-private is a mistake if any participating class is in a different
package or if subclasses exist outside the package.

### Internal state-setter on a link or registration object

When a relation object (Link, registration) exposes a setter for a back-reference that is managed
by the other end of the relation, that setter must be `protected`:

```java
// On the relation/registration object
protected void setOwner(OwnerType owner) {   // called only by owner's add/remove methods
    this.owner = owner;
}
```

**Known bug in MP03:** `RaceRegistration.setDriver(RacingDriver)` has no access modifier
(package-private). It should be `protected` by this rule, consistent with how equivalent methods
are declared in MP02.

---

## Where Package-Private (No Modifier) Is Correct

Package-private is correct exactly when **all** of the following hold:

1. The method or constructor is internal infrastructure, not public API.
2. No subclass outside the current package will ever need to call it.
3. The class is not designed for extension across package boundaries.

In practice in this codebase, this applies to:

- **Part constructors in Composition** — the Part is always in the same package as the Whole
  (because the Whole's factory method must call `new Part(...)`), and Parts are not subclassed
  across packages. Package-private constructor is correct here.
- Utility or helper methods fully internal to one package with no inheritance involved.

Everywhere else — use `protected`.

---

## Summary Table

| Location | Correct modifier | Reason |
|---|---|---|
| Abstract base class constructor | `protected` | Only subclasses call it; signals intent |
| Concrete subclass constructor | `public` | External code creates instances |
| Part constructor (Composition) | package-private | Only the Whole's factory calls it; same package guaranteed |
| `addPart(Part)` on Whole | `protected` | Called by Part constructor; subclass access may be needed |
| `removePart(Part)` on Whole | `protected` | Called by `Part.destroy()`; subclass access may be needed |
| `addLink(Link)` on end-class | `protected` | Called by Link constructor |
| `removeLink(Link)` on end-class | `protected` | Called by `Link.destroyAssociation()` |
| Internal back-reference setter on Link | `protected` | Called by the owning end-class; not public API |
| Transition helpers on abstract base (e.g. `checkAlive`, `prepareTransition`) | `protected` | Only subclasses use them for state transitions |

---

---

# Part IV — Additional Relation Types

Source reference: MP03 (`overlapping`, `dynamic`, `multi`, `aspect`, `poly` packages)

---

## Updated Decision Guide (all relation types)

```
1. Does the connection between ClassA and ClassB carry its own data attributes?
   YES → Relation 2 (Association Class)
   NO  → continue

2. Can an instance of ClassB exist independently of ClassA?
   NO → Relation 3 (Composition)
      → additionally need key lookup? → also Relation 4 (Qualified Association)
   YES → continue

3. Does an object need to hold multiple roles simultaneously, where each role
   has its own distinct set of attributes, and the set of active roles can vary
   per instance?
   YES → Relation 5 (Overlapping Classification)
   NO  → continue

4. Does an object's classification change over time (it transitions from one
   type to another, taking its data with it)?
   YES → Relation 6 (Dynamic Classification)
   NO  → continue

5. Does an object need to be classified along two or more completely independent
   axes at the same time?
   YES → Relation 8 (Multi-Aspect Inheritance)
   NO  → continue

6. Do ClassA and ClassB simply need to navigate to each other, with no data on
   the link and no ownership?
   YES → Relation 1 (Simple Bidirectional Association)
```

---

## Relation 5 — Overlapping Classification

### When to use

Apply this relation when:
- A single object can simultaneously hold **multiple roles**, each of which has its own attributes.
- The set of active roles varies per instance — one object may have roles A and B, another only C,
  another all three.
- Roles can coexist on the same object without conflict (they "overlap").

Trigger questions:
- *"Can the same object be both an X and a Y at the same time, each with different data fields?"*
  → If yes, Overlapping Classification.
- *"Is each role meaningful on its own, with attributes that belong exclusively to that role?"*
  → If yes, model each role as a separate class.

Do not use simple inheritance here — a subclass can only represent one classification, not multiple
simultaneously.

### What it is built around

**Three components per role:**

1. A **role enum** listing all possible roles.
2. A **role data class** holding the attributes for that role (a plain class, no inheritance).
3. Fields on the main object: one `EnumSet<RoleEnum>` for which roles are active, and one nullable
   reference per possible role data class.

```java
// Role enum
public enum RoleType {
    ROLE_A, ROLE_B, ROLE_C
}

// Role data classes — plain classes, each with its own fields and setters
public class RoleAData {
    private String attrX;
    private int attrY;
    // getters, setters with validation
}

public class RoleBData {
    private double attrZ;
    // getters, setters with validation
}

// Main class
public class Subject {
    private final EnumSet<RoleType> roles;
    private RoleAData roleAData;   // null if ROLE_A not active
    private RoleBData roleBData;   // null if ROLE_B not active
    private boolean created = false;
}
```

### Construction pattern — two-phase

Overlapping classification uses a **two-phase construction** to ensure that every declared role has
its data populated before the object is used.

**Phase 1 — declare roles and populate role data:**

```java
Subject s = new Subject("name", EnumSet.of(RoleType.ROLE_A, RoleType.ROLE_B));
s.setRoleAData("valueX", 42);
s.setRoleBData(3.14);
```

**Phase 2 — finalize:**

```java
s.create();   // validates all declared roles have their data, then locks the object
```

The `create()` method checks that every role in the `EnumSet` has a corresponding non-null data
object. If any are missing, it throws. After `create()` completes the object is valid and
consistent.

```java
public void create() {
    if (created)
        throw new IllegalStateException("create() must not be called twice!");
    if (roles.contains(RoleType.ROLE_A) && roleAData == null)
        throw new IllegalStateException("RoleAData not initialized!");
    if (roles.contains(RoleType.ROLE_B) && roleBData == null)
        throw new IllegalStateException("RoleBData not initialized!");
    created = true;
    // add to extent here
}
```

The role-data setters must guard against being called after `create()`:

```java
public void setRoleAData(String attrX, int attrY) {
    if (!roles.contains(RoleType.ROLE_A))
        throw new UnsupportedOperationException("ROLE_A is not active on this object!");
    if (created)
        throw new IllegalStateException("Object is already finalized — role data cannot be replaced!");
    this.roleAData = new RoleAData(attrX, attrY);
}
```

### API for reading role data — correct approach

**The correct pattern:** expose one getter per role that returns the entire role data object wrapped
in `Optional`. The role data object's own getters are used to access individual fields.

```java
public Optional<RoleAData> getRoleA() {
    return Optional.ofNullable(roleAData);
}

public Optional<RoleBData> getRoleB() {
    return Optional.ofNullable(roleBData);
}
```

**At the call site:**

```java
// Safe access — do something only if the role is present
subject.getRoleA().ifPresent(role -> System.out.println(role.getAttrX()));

// Access with fallback
String value = subject.getRoleA()
        .map(RoleAData::getAttrX)
        .orElse("N/A");

// Access when role is guaranteed (e.g. after hasRole() check)
subject.getRoleA().orElseThrow(() ->
        new UnsupportedOperationException("ROLE_A is not active!"));
```

**Why this is correct — and what to avoid:**

Do NOT proxy individual fields from the role data class through the main object. The following is
wrong:

```java
// WRONG — do not do this
public String getAttrX() {
    if (!roles.contains(RoleType.ROLE_A))
        throw new UnsupportedOperationException("...");
    return roleAData.getAttrX();
}

public int getAttrY() {
    if (!roles.contains(RoleType.ROLE_A))
        throw new UnsupportedOperationException("...");
    return roleAData.getAttrY();
}
```

This is wrong because:
- It duplicates every getter from every role class onto the main class — grows unboundedly as roles
  and fields are added.
- The role check is repeated for every field, scattered across dozens of methods.
- The caller cannot treat the role as a unit — they must call the main object for each field
  individually.

The correct pattern gives the caller the role object; the role object handles its own fields.

### Boolean helper

Always provide a `hasRole(RoleType)` method for cheap pre-checks without unwrapping an Optional:

```java
public boolean hasRole(RoleType role) {
    return roles.contains(role);
}

public EnumSet<RoleType> getRoles() {
    return EnumSet.copyOf(roles);   // defensive copy — caller cannot modify the set
}
```

---

## Relation 6 — Dynamic Classification

### When to use

Apply this relation when:
- An object's **type changes over time**. It starts as one classification and transitions to
  another, carrying its core identity with it.
- Each classification has its own distinct set of attributes.
- An object can only be in one classification at any given time (unlike overlapping).
- The history of previous states does not need to be preserved.

Trigger questions:
- *"Can this object go from being an X to being a Y, keeping the same identity?"* → Dynamic.
- *"After transitioning, should the old state object cease to exist?"* → Yes, that is the invariant.

Do not use a single class with a state field — that forces all state-specific attributes onto one
class, making every field conditionally valid. Model each state as its own concrete subclass.

### What it is built around

An **abstract base class** holds the identity data (fields that do not change across states) and
any associations that must survive transitions. Each **concrete subclass** holds only the
state-specific attributes.

```java
public abstract class Base {
    private String identityField;     // survives all transitions
    private Set<Link> links = new HashSet<>();  // associations transferred during transition
    private boolean dead = false;

    protected Base(String identityField) { ... }   // protected constructor

    // transition helpers — protected, called only by subclass transition methods
    protected void checkAlive() {
        if (dead) throw new IllegalStateException("Already transitioned!");
    }
    protected void prepareTransition() {
        dead = true;
        // remove from extent
    }
    protected void finalizeTransition() {
        links.clear();
    }
}

public class StateA extends Base {
    private String stateAField;

    public StateA(String identityField, String stateAField) {
        super(identityField);
        setStateAField(stateAField);
        addToExtent();
    }

    public StateB transitionToB(String stateBField) {
        checkAlive();
        prepareTransition();
        StateB next = new StateB(getIdentityField(), stateBField);
        getLinks().forEach(next::addLink);   // transfer associations
        finalizeTransition();
        return next;
    }
}
```

### Transition protocol — always followed in this order

Every transition method on every concrete subclass must follow this exact sequence:

```
1. checkAlive()             — guard against double-transition
2. prepareTransition()      — mark old object as dead, remove from extent
3. new ConcreteState(...)   — create the new state object (adds itself to extent)
4. transfer associations    — copy any links/registrations to the new object
5. finalizeTransition()     — clear the old object's association collections
6. return new state object
```

The caller receives the new state object and replaces their reference. The old object is inert.

### Visibility of transition helpers

`checkAlive()`, `prepareTransition()`, and `finalizeTransition()` are `protected` — they are called
only by subclass transition methods and must never be called by external code.

### State of a transitioned object

After a transition completes, the old object:
- Has `dead == true`.
- Has been removed from the extent.
- Has empty association collections.
- Will throw `IllegalStateException` if any transition method is called on it again.

---

## Relation 7 — Multiple Classification via Interface

### When to use

Apply this relation when:
- A class needs to **satisfy two or more classification contracts** simultaneously, but the
  classifications come from **different inheritance hierarchies** that cannot be merged.
- One classification comes from an inheritance chain (`extends`) and one or more come from
  capability contracts (`implements`).

Trigger question:
- *"Does this class have a primary type identity (from a superclass) AND a secondary capability
  that other unrelated classes also have?"* → Use an interface for the secondary capability.

### What it is built around

An interface defines the capability contract — the methods every class claiming that classification
must implement:

```java
public interface CapabilityContract {
    String getIdentifier();
    String getCategory();
    int getMeasure();
}
```

A class with primary identity from inheritance also implements the interface:

```java
// Primary identity comes from the superclass
// Secondary classification comes from the interface
public class ConcreteEntity extends PrimaryBase implements CapabilityContract {
    @Override
    public String getIdentifier() { return /* own field */ ; }

    @Override
    public String getCategory() { return /* computed value */ ; }

    @Override
    public int getMeasure() { return /* computed from own fields */ ; }
}
```

Another completely unrelated class can also implement the same interface:

```java
public class OtherEntity extends OtherBase implements CapabilityContract {
    @Override
    public String getIdentifier() { ... }
    // ...
}
```

Code that only cares about the capability can accept `CapabilityContract` as the parameter type
and work with both `ConcreteEntity` and `OtherEntity` polymorphically.

### Extent guard in multi-level inheritance

When a base class calls `addToExtent()` in its constructor and a subclass also calls
`addToExtent()`, the object gets registered twice. Guard against this with a class identity check
in the base constructor:

```java
public class Base {
    public Base(...) {
        // ...
        if (getClass() == Base.class) addToExtent();   // only when not subclassed
    }
}

public class Sub extends Base {
    public Sub(...) {
        super(...);
        // ...
        addToExtent();   // Sub registers itself; Base did not register because getClass() != Base.class
    }
}
```

---

## Relation 8 — Multi-Aspect Inheritance

### When to use

Apply this relation when:
- An object needs to be classified along **two or more completely independent axes** simultaneously.
- Each axis has multiple variants.
- Every combination of variants across all axes is valid.

Trigger question:
- *"Can the type along Axis 1 change independently of the type along Axis 2?"* → If yes,
  multi-aspect. If the axes are correlated (certain combos are invalid), reconsider.

Classic sign: you are tempted to create a class for every combination (`TypeAVariant1`,
`TypeAVariant2`, `TypeBVariant1`, `TypeBVariant2`, ...). That combinatorial explosion is what
multi-aspect inheritance prevents.

### What it is built around

Use **generics** to express the independent axes. The base class is generic over one axis. The
other axis is expressed through normal inheritance of the base:

```java
// Axis 2 — varies independently; expressed as a type parameter bound
public abstract class Axis2Base {
    public abstract String getAxis2Label();
    public abstract int getAxis2Value();
}

public class Axis2VariantX extends Axis2Base { ... }
public class Axis2VariantY extends Axis2Base { ... }

// Base class generic over Axis 2
public abstract class Base<T extends Axis2Base> {
    private final T axis2;

    protected Base(T axis2) {
        if (axis2 == null) throw new IllegalArgumentException("Axis2 is required!");
        this.axis2 = axis2;
    }

    public T getAxis2() { return axis2; }

    public abstract String getAxis1Description();   // Axis 1 — implemented by subclasses
}

// Axis 1 variants — subclasses of Base, still generic over Axis 2
public class Axis1VariantA<T extends Axis2Base> extends Base<T> {
    private String axis1SpecificField;

    public Axis1VariantA(String axis1SpecificField, T axis2) {
        super(axis2);
        setAxis1SpecificField(axis1SpecificField);
        addToExtent();
    }

    @Override
    public String getAxis1Description() { return "Variant A — " + axis1SpecificField; }
}

public class Axis1VariantB<T extends Axis2Base> extends Base<T> { ... }
```

### Combining axes at construction time

The caller selects one variant per axis and combines them:

```java
// Axis1VariantA combined with Axis2VariantX
Base<Axis2VariantX> entry = new Axis1VariantA<>("fieldValue", new Axis2VariantX());

// Axis1VariantA combined with Axis2VariantY — same Axis1, different Axis2
Base<Axis2VariantY> other = new Axis1VariantA<>("fieldValue", new Axis2VariantY());
```

No class per combination is needed. N variants on Axis 1 and M variants on Axis 2 produces N + M
classes (not N × M).

### The Axis 2 object is immutable after construction

The Axis 2 object is stored in a `final` field on the base class. It is set once in the constructor
and never replaced. If the Axis 2 classification needs to change, that is a transition — use
Dynamic Classification (Relation 6) instead.

---

## Relation 9 — Polymorphism via Abstract Base Class

### When to use

Apply this relation when:
- Multiple concrete classes share common fields and behavior but differ in how they compute or
  produce certain values.
- The shared fields live in one place; the varying behavior is declared as `abstract` methods.
- Code that works with "any variant" should depend on the abstract base type, not on any specific
  concrete subclass.

Trigger question:
- *"Do these classes share state but differ in behavior?"* → Abstract base + concrete subclasses.

This is not a relation between instances — it is a classification hierarchy. It is listed here
because it affects how to structure the API and how concrete subclasses register themselves.

### What it is built around

An `abstract` base class holds all shared fields with their getters and setters. It declares
`abstract` methods for the behavior that each concrete subclass must provide:

```java
public abstract class Base {
    private String sharedField;

    protected Base(String sharedField) {
        setSharedField(sharedField);
        // do NOT call addToExtent() here — only concrete subclasses register themselves
    }

    public abstract int computeValue(int input);
    public abstract String getTypeName();

    // Non-abstract method using abstract method — polymorphism within the base
    public int getMaxValue() {
        return computeValue(1);
    }

    // shared getters/setters...
}

public class ConcreteVariantA extends Base {
    public ConcreteVariantA(String sharedField) {
        super(sharedField);
        addToExtent();   // only here, after all fields are set
    }

    @Override
    public int computeValue(int input) { ... }

    @Override
    public String getTypeName() { return "Variant A"; }
}
```

### Abstract base constructor is always protected

The base constructor is `protected` — it is only ever called via `super(...)` from a concrete
subclass. It must not be `public` (nothing should instantiate the base directly) and must not be
package-private (subclasses in other packages must be able to call `super(...)`).

### `addToExtent()` placement in inheritance chains

`addToExtent()` must be called **once per object**, in the most concrete constructor that runs.
Rules:
- The abstract base constructor must **never** call `addToExtent()`.
- Each concrete leaf class calls `addToExtent()` as the last statement in its own constructor.
- If an intermediate class (neither abstract nor the leaf) exists, use the `getClass() == ThisClass.class` guard to call `addToExtent()` only when not further subclassed.

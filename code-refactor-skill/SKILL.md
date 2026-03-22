---
name: code-refactor
description: >
  Code smell detection and refactoring guidance. Scans codebases for 22 known
  code smells across 5 categories (bloaters, OOP abusers, change preventers,
  dispensables, couplers) and recommends targeted refactoring techniques. Triggers on:
  refactoring requests, code review, code quality analysis, or when user says
  "smell", "refactor", "cr scan", or "cr".
---

# Code Refactor

Detect code smells and recommend refactoring techniques. Based on the catalog from [refactoring.guru](https://refactoring.guru/refactoring/smells). This skill operates in two modes:

1. **Background Mode**: Smell-awareness during code review and implementation
2. **Command Mode**: Explicit scanning and analysis via `cr` commands

## BACKGROUND MODE (Active During Code Reviews & Refactoring)

When reviewing or modifying code, keep these smell categories in mind. Flag smells when you see them — don't wait to be asked.

### Smell Categories at a Glance

| Category | What to Watch For |
|----------|-------------------|
| **Bloaters** | Methods/classes that are too big, too many params, primitive overuse |
| **OOP Abusers** | Wrong inheritance, switch-instead-of-polymorphism, temporary fields |
| **Change Preventers** | One change forces changes everywhere else |
| **Dispensables** | Dead code, lazy classes, speculative abstractions, explanatory comments |
| **Couplers** | Classes too intimate with each other, long delegation chains |

### When to Flag

- During code review: note smells alongside other feedback
- During implementation: if you're about to *create* a smell, pause and reconsider
- During refactoring: identify the root smell before choosing a technique

### Severity Triage

Not all smells need immediate action. Use this priority:

| Severity | Action | Examples |
|----------|--------|----------|
| **High** | Fix now — actively causing bugs or blocking changes | Shotgun Surgery, Divergent Change, Duplicate Code |
| **Medium** | Fix soon — making code harder to understand or extend | Long Method, Large Class, Feature Envy, Data Clumps |
| **Low** | Note for later — minor quality issues | Lazy Class, Comments, Speculative Generality |

---

## COMMAND MODE (On-Demand)

### `cr scan` - Full Smell Scan

Scan the current codebase (or specified files) for all 22 code smells. For each smell found:

1. **Identify** the smell by name and category
2. **Locate** the specific code (file, line, method/class)
3. **Explain** why it's a problem in this context
4. **Recommend** the specific refactoring technique(s) to fix it
5. **Prioritize** by severity (High / Medium / Low)

Output format:
```
## Smell Scan Results

### HIGH SEVERITY

#### [Smell Name] — [Category]
- **Location**: `file.py:42` in `ClassName.method_name`
- **Problem**: [Why this is harmful here]
- **Fix**: [Specific refactoring technique] — [brief how-to]

### MEDIUM SEVERITY
...

### LOW SEVERITY
...

## Summary
- Total smells found: [N]
- High: [N] | Medium: [N] | Low: [N]
- Top recommendation: [most impactful fix]
```

---

### `cr scan bloaters` - Category-Specific Scan

Scan for smells in a specific category only. Valid categories:

| Command | Scans For |
|---------|-----------|
| `cr scan bloaters` | Long Method, Large Class, Primitive Obsession, Long Parameter List, Data Clumps |
| `cr scan oop-abusers` | Alternative Classes with Different Interfaces, Refused Bequest, Switch Statements, Temporary Field |
| `cr scan change-preventers` | Divergent Change, Parallel Inheritance Hierarchies, Shotgun Surgery |
| `cr scan dispensables` | Comments, Duplicate Code, Data Class, Dead Code, Lazy Class, Speculative Generality |
| `cr scan couplers` | Feature Envy, Inappropriate Intimacy, Incomplete Library Class, Message Chains, Middle Man |

---

### `cr check <file-or-directory>` - Targeted Check

Scan a specific file or directory for code smells. Useful for:
- Reviewing a single file before committing
- Checking a module after refactoring
- Validating that a fix didn't introduce new smells

---

### `cr explain <smell-name>` - Smell Deep Dive

Get a detailed explanation of a specific code smell:
- What it is and how to recognize it
- Why it's harmful
- Step-by-step refactoring techniques to fix it
- Code examples (before/after)

Example: `cr explain feature-envy`

Valid smell names: `long-method`, `large-class`, `primitive-obsession`, `long-parameter-list`, `data-clumps`, `alternative-classes`, `refused-bequest`, `switch-statements`, `temporary-field`, `divergent-change`, `parallel-inheritance`, `shotgun-surgery`, `comments`, `duplicate-code`, `data-class`, `dead-code`, `lazy-class`, `speculative-generality`, `feature-envy`, `inappropriate-intimacy`, `incomplete-library-class`, `message-chains`, `middle-man`

---

### `cr refactor <smell-name>` - Guided Refactoring

Start a guided refactoring session for a specific smell:

1. Locate all instances of the smell in the codebase
2. For each instance, present:
   - The problematic code
   - The recommended refactoring technique
   - A proposed fix
3. Apply fixes one at a time with user confirmation
4. Run a follow-up check to ensure no new smells were introduced

---

### `cr summary` - Codebase Health Summary

Generate a high-level health report:

```
## Codebase Health Report

**Overall**: [Clean / Minor Issues / Needs Attention / Significant Debt]

### By Category
| Category | Smells Found | Severity |
|----------|-------------|----------|
| Bloaters | [N] | [High/Medium/Low] |
| OOP Abusers | [N] | [High/Medium/Low] |
| Change Preventers | [N] | [High/Medium/Low] |
| Dispensables | [N] | [High/Medium/Low] |
| Couplers | [N] | [High/Medium/Low] |

### Top 3 Actions
1. [Most impactful refactoring opportunity]
2. [Second most impactful]
3. [Third most impactful]
```

---

## DETECTION HEURISTICS

Quick rules of thumb for identifying smells during regular work:

### Bloaters
- **Long Method**: >10 lines? Worth questioning. >30 lines? Almost certainly too long.
- **Large Class**: >200 lines or >10 methods? Check if it has multiple responsibilities.
- **Primitive Obsession**: Using strings/ints where a domain object would clarify intent?
- **Long Parameter List**: >3 parameters? Consider an object.
- **Data Clumps**: Same 3+ variables appearing together in multiple places?

### OOP Abusers
- **Alternative Classes**: Two classes doing the same thing with different names?
- **Refused Bequest**: Subclass ignoring or overriding most parent methods?
- **Switch Statements**: Same type-based switch in multiple places?
- **Temporary Field**: Fields that are null/empty most of the time?

### Change Preventers
- **Divergent Change**: One class modified for multiple unrelated reasons?
- **Shotgun Surgery**: One change touching 5+ files?
- **Parallel Inheritance**: Creating a subclass forces creating another subclass elsewhere?

### Dispensables
- **Comments**: Comment explains *what*, not *why*? Code should speak for itself.
- **Duplicate Code**: Seen this logic before? Even with slight variations?
- **Data Class**: Class with only getters/setters and no behavior?
- **Dead Code**: Unreachable code, unused variables, uncalled methods?
- **Lazy Class**: Class with 1-2 trivial methods?
- **Speculative Generality**: Abstract class with only one subclass? Unused parameters?

### Couplers
- **Feature Envy**: Method using another object's data more than its own?
- **Inappropriate Intimacy**: Class reaching into another's private internals?
- **Incomplete Library Class**: Working around a library's limitations?
- **Message Chains**: `a.b().c().d()` — client knows too much about structure?
- **Middle Man**: Class that only delegates without adding value?

---

## COMMANDS SUMMARY

| Command | Action |
|---------|--------|
| `cr scan` | Full smell scan across all categories |
| `cr scan <category>` | Scan for a specific smell category |
| `cr check <path>` | Targeted scan of a file or directory |
| `cr explain <smell>` | Deep dive on a specific smell |
| `cr refactor <smell>` | Guided refactoring session |
| `cr summary` | Codebase health report |

### `cr technique <technique-name>` - Technique Deep Dive

Get a detailed explanation of a specific refactoring technique:
- What it does and when to use it
- Step-by-step how to apply it
- Which smells it fixes

Example: `cr technique extract-method`

Valid technique categories: Composing Methods, Moving Features between Objects, Organizing Data, Simplifying Conditional Expressions, Simplifying Method Calls, Dealing with Generalization

---

## COMMANDS SUMMARY (updated)

| Command | Action |
|---------|--------|
| `cr scan` | Full smell scan across all categories |
| `cr scan <category>` | Scan for a specific smell category |
| `cr check <path>` | Targeted scan of a file or directory |
| `cr explain <smell>` | Deep dive on a specific smell |
| `cr refactor <smell>` | Guided refactoring session |
| `cr technique <name>` | Deep dive on a refactoring technique |
| `cr summary` | Codebase health report |

## References
- `references/code-smells.md` - Complete catalog of all 22 code smells with detection and fix details
- `references/refactoring-techniques.md` - Complete catalog of 66 refactoring techniques across 6 categories

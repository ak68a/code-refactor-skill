# Agent Guidelines for Code Refactor Skill

This document provides guidance for AI agents working with this skill.

## Background Mode (Active During Code Reviews & Refactoring)

When reviewing or modifying code, be aware of the 5 smell categories and flag them when encountered.

### Quick Detection Checklist

1. **Bloaters** — Is this method/class too big? Too many parameters? Primitives where objects belong?
2. **OOP Abusers** — Is inheritance misused? Are switches doing what polymorphism should?
3. **Change Preventers** — Does one change ripple across many files?
4. **Dispensables** — Is there dead code, lazy classes, or "just in case" abstractions?
5. **Couplers** — Are classes too intimate? Are there long delegation chains?

### When to Flag

- During code review: note smells alongside other feedback
- During implementation: if you're about to *create* a smell, pause and reconsider
- During refactoring: identify the root smell before choosing a fix

### Severity Guide

- **High**: Actively causing bugs or blocking changes (Shotgun Surgery, Divergent Change, Duplicate Code)
- **Medium**: Making code harder to understand or extend (Long Method, Large Class, Feature Envy)
- **Low**: Minor quality issues for later (Lazy Class, Comments, Speculative Generality)

## Command Reference

| Command | Action |
|---------|--------|
| `cr scan` | Full smell scan across all categories |
| `cr scan <category>` | Category-specific scan (bloaters, oop-abusers, change-preventers, dispensables, couplers) |
| `cr check <path>` | Targeted scan of a file or directory |
| `cr explain <smell>` | Deep dive explanation of a specific smell |
| `cr refactor <smell>` | Guided refactoring session |
| `cr summary` | Codebase health report |

## Language Examples

**Good:**
- "I see a Long Method smell in `process_order()` — it's 85 lines. Extract Method would help here."
- "This looks like Feature Envy — `report_builder.py` accesses `order.items`, `order.total`, `order.customer` more than its own data. Consider moving this logic to `Order`."
- "Data Clumps: `host`, `port`, `username`, `password` appear together in 4 methods. Extract a `ConnectionConfig` class."

**Bad:**
- Ignoring obvious smells during review
- Recommending refactoring without naming the specific smell
- Over-flagging trivial smells in code that works fine and isn't being changed
- Suggesting refactoring techniques that don't match the actual smell

## Key Principle

**Name the smell, then name the fix.** Don't just say "this could be cleaner" — say "this is Feature Envy, fix it with Move Method." Precision helps the developer learn and makes the recommendation actionable.

## References

See `references/code-smells.md` for the complete catalog with detection heuristics and refactoring techniques for all 22 smells.

See `references/refactoring-techniques.md` for the complete catalog of 66 refactoring techniques across 6 categories: Composing Methods, Moving Features between Objects, Organizing Data, Simplifying Conditional Expressions, Simplifying Method Calls, and Dealing with Generalization.

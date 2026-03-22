# Code Refactor Skill

Code smell detection and refactoring guidance for any codebase. Identifies 22 known code smells across 5 categories and recommends targeted refactoring techniques.

Based on the code smell catalog from [refactoring.guru](https://refactoring.guru/refactoring/smells).

## Who this is for

- Developers who want systematic code quality analysis
- Teams using AI coding assistants for code review
- Anyone learning to recognize and fix code smells

## How to Use This Skill

### Option A: Using skills.sh (recommended)

Install this skill with a single command:

```bash
npx skills add https://github.com/ak68a/code-refactor-skill --skill code-refactor-skill
```

Then use the skill in your AI agent:
> Scan this project for code smells

### Option B: Claude Code Plugin

#### Personal Usage

1. Add the marketplace:

```bash
/plugin marketplace add ak68a/code-refactor-skill
```

2. Install the Skill:

```bash
/plugin install code-refactor@code-refactor-skill
```

#### Project Configuration

To automatically provide this Skill to everyone working in a repository, configure the repository's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "code-refactor@code-refactor-skill": true
  },
  "extraKnownMarketplaces": {
    "code-refactor-skill": {
      "source": {
        "source": "github",
        "repo": "ak68a/code-refactor-skill"
      }
    }
  }
}
```

### Option C: Manual install

1. Clone this repository
2. Install or symlink the `code-refactor-skill/` folder following your tool's official skills installation docs
3. Use your AI tool and ask it to use the "code-refactor" skill

## What This Skill Detects

### Bloaters

Code that has grown too large to work with effectively.

| Smell | What It Is |
|-------|------------|
| **Long Method** | Methods with too many lines |
| **Large Class** | Classes doing too much |
| **Primitive Obsession** | Primitives instead of domain objects |
| **Long Parameter List** | Methods with too many parameters |
| **Data Clumps** | Variable groups that always appear together |

### Object-Orientation Abusers

Incorrect application of OOP principles.

| Smell | What It Is |
|-------|------------|
| **Alternative Classes with Different Interfaces** | Duplicate classes with different names |
| **Refused Bequest** | Subclasses that ignore inherited behavior |
| **Switch Statements** | Conditionals replacing polymorphism |
| **Temporary Field** | Fields used only in specific circumstances |

### Change Preventers

Design that makes changes expensive.

| Smell | What It Is |
|-------|------------|
| **Divergent Change** | One class changed for multiple unrelated reasons |
| **Parallel Inheritance Hierarchies** | Mirrored class hierarchies |
| **Shotgun Surgery** | One change scattered across many classes |

### Dispensables

Code whose absence would make things better.

| Smell | What It Is |
|-------|------------|
| **Comments** | Compensating for unclear code |
| **Duplicate Code** | Near-identical code fragments |
| **Data Class** | Classes with only fields and accessors |
| **Dead Code** | Unused variables, methods, or classes |
| **Lazy Class** | Classes that don't justify their existence |
| **Speculative Generality** | Abstractions built for a future that never came |

### Couplers

Excessive dependencies between classes.

| Smell | What It Is |
|-------|------------|
| **Feature Envy** | Methods using another class's data more than their own |
| **Inappropriate Intimacy** | Classes breaking each other's encapsulation |
| **Incomplete Library Class** | Libraries missing needed functionality |
| **Message Chains** | Long chains of method calls across objects |
| **Middle Man** | Classes that only delegate |

## Commands

| Command | When to Use |
|---------|-------------|
| `cr scan` | Full smell scan across all categories |
| `cr scan <category>` | Scan a specific category |
| `cr check <path>` | Check a specific file or directory |
| `cr explain <smell>` | Learn about a specific smell |
| `cr refactor <smell>` | Start a guided refactoring session |
| `cr summary` | Get a codebase health report |
| `cr technique <name>` | Learn about a refactoring technique |

## Skill Structure

```text
code-refactor-skill/
  SKILL.md
  references/
    code-smells.md - Complete catalog of all 22 code smells
    refactoring-techniques.md - Complete catalog of 66 refactoring techniques
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This skill is open-source and available under the MIT License. See [LICENSE](LICENSE) for details.

# AI-Driven Development: Adding .env Support to xc

This repository documents the process of adding `.env` file support to [xc](https://github.com/joerdav/xc), a Markdown-based task runner, using AI as a pair programmer.

## About This Project

**What:** Added `.env` file loading to xc ([Issue #162](https://github.com/joerdav/xc/issues/162))  
**How:** TDD with AI, structured context files, disciplined process  
**Result:** [Production-ready PR #167](https://github.com/joerdav/xc/pull/167)  
**Time:** ~2.5 hours from fork to PR  

## The `.ai/` Folder Structure

This is the key to effective AI-driven development. Instead of better prompts, we built better **context**.

```
.ai/
├── agents.md                      # Who's working on what
├── context.md                     # Project overview, architecture
├── architecture/
│   ├── decisions.md               # Current design patterns
│   └── adrs/
│       └── 001-dotenv-support.md  # Design decisions for this feature
├── rules/
│   ├── code-style.md              # Go conventions
│   ├── testing.md                 # TDD workflow
│   └── commits.md                 # Commit message format
└── tasks/
    └── 001-dotenv-implementation.md  # Step-by-step implementation plan
```

## Key Files

### Context & Architecture
- **[`.ai/context.md`](.ai/context.md)** — Project overview, how xc works
- **[`.ai/architecture/decisions.md`](.ai/architecture/decisions.md)** — Current architecture patterns
- **[`.ai/architecture/adrs/001-dotenv-support.md`](.ai/architecture/adrs/001-dotenv-support.md)** — Why we chose this approach

### Rules & Process
- **[`.ai/rules/code-style.md`](.ai/rules/code-style.md)** — Go conventions and patterns
- **[`.ai/rules/testing.md`](.ai/rules/testing.md)** — TDD workflow (Red-Green-Refactor-Commit)
- **[`.ai/rules/commits.md`](.ai/rules/commits.md)** — Commit message format (one sentence, lowercase, imperative)

### Implementation Plan
- **[`.ai/tasks/001-dotenv-implementation.md`](.ai/tasks/001-dotenv-implementation.md)** — Complete step-by-step plan with TDD order

### Team
- **[`.ai/agents.md`](.ai/agents.md)** — Roles, current task, success criteria

## The Result

**PR:** [github.com/joerdav/xc/pull/167](https://github.com/joerdav/xc/pull/167)

**Stats:**
- 13 commits (8 feature + 5 fixes)
- 200 LOC (including tests)
- 84% code coverage
- 8/8 manual tests passed
- Zero bugs found in manual testing

**What was built:**
- Core `.env` loader with security checks
- `.env.local` override support
- CLI flags (`--env-file`, `--no-env`)
- Complete test suite
- Full documentation

## Key Design Decisions

### 1. Global Load at Startup
**Why:** Simple, predictable, matches ecosystem patterns (docker-compose, npm)  
**Alternative:** Per-task loading (rejected — too complex)

### 2. Load Order
1. System environment
2. `.env` file
3. `.env.local` file (overrides)
4. Task-level `Env:` statements
5. CLI inputs

**Why:** Allows defaults in `.env`, local overrides in `.env.local`, task-specific in definitions

### 3. Security First
- Skip world-readable files (chmod 644, 666)
- Log warning but continue
- Unix-only check (Windows doesn't have same permissions model)

**Why:** Prevents accidental secret exposure while not breaking workflows

## The TDD Process

Every feature followed Red → Green → Commit:

```bash
# Example cycle:
1. Write failing test
2. Run test (RED)
3. Write minimal code to pass
4. Run test (GREEN)
5. Refactor if needed
6. Commit
```

**Commit history:**
```
913bd57 add test for loadfile function
f7b803f add error context wrapping for file operations
9a4e5af move env loading after early exit checks
3b11b4c add test environment isolation helper
0894064 fix windows test skip to use runtime goos
e77d4bf document dotenv support in readme
9b64eca add env file cli flags
49c9e45 integrate dotenv loading into main
191bc20 add security check for world readable dotenv
1212748 support dotenv local overrides
1bce80a load env vars from dotenv file
8153e71 add dotenv loader with file not found handling
7793b82 add godotenv dependency
```

Each commit is atomic, builds on the previous, and tells a story.

## Lessons Learned

### 1. Structure > Prompts
The `.ai/` folder made all the difference. Instead of long prompts, we had structured context that AI (and humans) could reference.

### 2. Free Models Work
Used free models throughout. The key was good context, not expensive APIs.

### 3. TDD Keeps You Honest
Tests caught bugs AI introduced (like using `Load()` instead of `Overload()` for .env.local).

### 4. Small Commits Win
13 commits for 200 lines might seem like a lot, but each one is:
- Reviewable on its own
- Revertible if needed
- Part of the story
- A complete thought

### 5. Document Decisions
The ADR (Architecture Decision Record) became the source of truth. When AI suggested something different, we could reference the ADR.

## Using This Structure

Want to replicate this process?

### 1. Copy the `.ai/` Structure
```bash
mkdir -p .ai/{architecture/adrs,rules,tasks}
```

### 2. Document Before Coding
- **context.md** — What does the project do?
- **architecture/decisions.md** — How is it designed?
- **adrs/001-feature.md** — Why this approach?
- **rules/testing.md** — Your TDD workflow
- **tasks/001-implementation.md** — Step-by-step plan

### 3. Follow TDD
Write test → Run (red) → Implement → Run (green) → Commit

### 4. Keep Commits Small
One logical change per commit. Commit message: one sentence, lowercase, imperative.

### 5. Review Thoroughly
- Run all tests
- Manual testing
- Review your own code
- Fix issues in separate commits

## Blog Post

Read the full walkthrough: [AI-Driven Development: Adding .env Support to xc](https://sudoish.com/ai-driven-development-xc-dotenv)

## Resources

- **Original Issue:** [xc #162](https://github.com/joerdav/xc/issues/162)
- **Pull Request:** [xc #167](https://github.com/joerdav/xc/pull/167)
- **Working Fork:** [sudoish/xc](https://github.com/sudoish/xc)
- **xc Project:** [joerdav/xc](https://github.com/joerdav/xc)

## License

The `.ai/` folder structure and documentation are provided as examples for educational purposes. The actual xc code is licensed under its original license.

---

**Questions?** Open an issue or reach out on [Twitter/X](https://twitter.com/sudoish).

**Want more?** Follow the series on [sudoish.com](https://sudoish.com).

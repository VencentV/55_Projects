# 55_Projects

A private Python engineering program built around one goal:

Develop 55 real tools and applications that reflect the actual work of a security and automation infrastructure team — built with production standards, security discipline, and consistent output.

---

## What This Is

55 focused Python projects across three types:

- **CLI tools** — automation, validation, security checks, infrastructure utilities
- **Services / APIs** — lightweight backends, data pipelines, internal tooling
- **Web applications** — dashboards, platforms, full-stack builds

Every project solves one real problem, ships to a definition of done, and reflects how production systems actually behave.

---

## Project Mix

| Type | Target Count | Target % |
|------|-------------|---------|
| CLI | ~25 | 45% |
| Service / API | ~6 | 10% |
| Web App | ~25 | 45% |

Capstone projects (larger builds) are placed at slots 10, 20, 30, 40, 50, and 55.

---

## Definition of Done

A project is only complete when it:

1. Works under realistic production-style conditions
2. Passes its pre-defined benchmark
3. Passes all tests without modification
4. Has no hardcoded secrets
5. Has a `Project_README.md` covering: purpose, how to run, example output, and edge cases

---

## Repo Structure

```
/
├── README.md                   # This file
├── .gitignore                  # Enforces local-only folders and secret-safe defaults
├── Projects/                   # Only folder intended for project code to be pushed
│   └── #_project_name/         # One folder per project, # = slot number
│       ├── Project_README.md
│       ├── main.py
│       ├── tests/
│       └── sample_input/
│
├── Guideline/                  # Local planning docs (gitignored)
│   ├── PROJECT.md
│   ├── TRACKER.md
│   └── STANDARDS.md
│
├── CISCO/                      # Local-sensitive context (gitignored)
└── agent/                      # Local agent system and templates (gitignored)
```

---

## How Projects Are Selected

Projects are not picked by preference. Each candidate idea is scored across five dimensions:

1. **Cisco Signal Match** — does it mirror real team work?
2. **Skill Gap Value** — does it close a gap that matters?
3. **Scope Achievability** — can it be built to DoD without scope creep?
4. **Mix Fit** — does it help hit the 45/10/45 target?
5. **Reuse / Portfolio Signal** — does it produce a demonstrable artifact?

See [`agent/selection.md`](agent/selection.md) for the full rubric and log.

Local reference: selection and planning docs are maintained under `Guideline/` and `agent/`.

---

## Security Baseline

- No secrets, tokens, or private keys committed — ever
- All secret-like config via environment variables and `.env` (gitignored)
- Sensitive local files live in `CISCO/`, `agent/`, and `Guideline/` — local only, never pushed
- Run `git status` and a secret scan before every commit

### Push Policy

Only push:

- `README.md`
- `.gitignore`
- contents under `Projects/`

Do not push:

- `CISCO/`
- `agent/`
- `Guideline/`

---

## Tooling Standards

| Tool | Purpose |
|------|---------|
| Python 3.11+ | Runtime |
| pytest | Testing |
| ruff | Linting and formatting |
| mypy | Static type checking (recommended) |
| python-dotenv | Environment variable loading |
| FastAPI / Flask | Service and web backends |

See [`Guideline/STANDARDS.md`](Guideline/STANDARDS.md) for full per-type requirements.

Local reference: project standards are maintained in `Guideline/STANDARDS.md`.

---

## Progress

Local reference: tracker is maintained in `Guideline/TRACKER.md`.

Projects built: **0 / 55**

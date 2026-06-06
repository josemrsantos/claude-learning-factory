# Claude Learning Factory

A Claude project that generates personalised learning project instructions for any technology or subject.

---

## What it does

Point it at a technology you want to learn. It researches the current state of that technology first, then interviews you in a short conversation (five questions maximum), and produces two ready-to-use files tailored to your level, goals, and learning style:

- **`[technology]-project-instructions.md`** — the system prompt for your learning project
- **`UPDATE_KNOWLEDGE.md`** — a snapshot of the technology's current state (latest stable version, recent breaking changes, deprecated patterns, notable new features), used to keep what you are taught accurate from day one

The generated learning project behaves like a senior engineer who knows the technology well and knows how to teach it — challenging you to reason before giving answers, grounding explanations in production reality, and keeping you hands-on throughout. It also:

- **Visualises structure** — generates clean SVG diagrams when explaining architecture, data flow, or component relationships, where prose alone would be insufficient

---

## How to use it

### Step 1 — Set up this project in Claude

1. Create a new Project in Claude and name it something like *Learning Factory*
2. Open **Project Settings → Project Instructions**
3. Paste the full contents of [`INSTRUCTIONS.md`](./INSTRUCTIONS.md) into that field
4. Save

### Step 2 — Generate your learning project files

1. Start a new chat inside the project
2. Tell Claude what technology or subject you want to learn
3. Claude will immediately research the current state of that technology, then ask you up to five short questions
4. Download both files when Claude delivers them: `[technology]-project-instructions.md` and `UPDATE_KNOWLEDGE.md`

### Step 3 — Set up your learning project

1. Create a new Project in Claude named after the technology (e.g. *Rust*, *dbt*, *Kubernetes*)
2. Open **Project Settings → Project Instructions** and paste the contents of `[technology]-project-instructions.md`
3. Open **Project Settings → Project Knowledge** and upload `UPDATE_KNOWLEDGE.md`
4. Start a new chat inside that project — you're ready to go

---

## License

[MIT](./LICENSE)
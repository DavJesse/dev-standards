# Developer SOP – My Personal Standards for Code Quality & Collaboration  
**Owner:** David Jesse Odhiambo  
**Applies To:** Any project I work on — solo or with a team  
**Tools I Use:** GitHub, Git, Docker, VS Code, REST APIs, SQLite/PostgreSQL/MySQL, CI/CD (GitHub Actions, Vercel, Netlify)

---

## 1. Project Initialization
- Each project gets its own GitHub repo with:
  - `README.md` (mandatory)
  - `LICENSE`
  - `.gitignore` matching project stack
- Protected `main` branch + required PR reviews before merge
- Clear repo naming convention: `projectname-stack` (e.g., `stockfolio-nextjs`)

---

## 2. Documentation Standards
I treat documentation as a first-class citizen.

**README.md** must include:
1. Project name & short description  
2. Purpose / problem it solves  
3. Installation guide  
4. Quick start commands  
5. Key features list  
6. License info  

Other docs I maintain when applicable:
- `docs/openapi.yaml` → API endpoints, request/response examples
- `docs/architecture.mmd` → System diagrams, data flow
- `docs/schema.mmd` → Database tables & ERDs
- `CHANGELOG.md` → Version history, semantic versioning
- `docs/deployment.md` → Environment setup & deploy steps
- `CONTRIBUTING` → Guidelines to contributing to repository

---

## 3. Git Branching Workflow
- `main` → Production-ready  
- `develop` → Staging / integration  
- `feature/<issue-number><issue-description>` → New features
- `chore/<issue-number><issue-description>` → Tooling and configuration
-  `docs/<issue-number><issue-description>` → Documentation
- `test/<issue-number><issue-description>` → Testing
- `bugfix/<issue-number><issue-description>` → Bug fixes
- `release/v<version-number>` → Release branch
- PRs reviewed by at least 1 person before merge  
- Merge via **Squash & Merge** to keep history clean

---

## 4. Code Quality & Testing
- Follow language-specific style guides (Go fmt, ESLint, Prettier)
- Use self-documenting code with meaningful variable & function names
- Write tests for core logic (unit & integration)
- Commit messages follow **Conventional Commits**:
  - feat: add JWT login (#12)
  - fix: correct navbar alignment (#13)

---

## 5. CI/CD & Deployment
- Local `.env` files never committed — use `.env.sample` for reference  
- CI checks: lint → test → build → deploy
- Deployment strategy documented in `docs/deployment.md`
- Rollback plan in case of failed deployment

---

## 6. Maintenance & Housekeeping
- Archive stale repos quarterly  
- Remove unused dependencies  
- Update docs when features change  
- Run security audits monthly

---

**Note:** These standards ensure that whether I’m working alone or in a team, my projects remain understandable, maintainable, and easy to onboard new contributors.

# Commit Style Guide – Dragon & Garuda Network

This document provides simple conventions for writing commits and pull requests in this repository.

---

## 1. Direct Commits (lightweight changes)

Use **direct commits to `main`** when making non-functional edits:

- Updating `README.md`
- Writing or refining docs (`/docs/`)
- Editing `LICENSE`, `.gitignore`, or `CONTRIBUTING.md`

✅ Keep commit messages **short + descriptive**:

```bash
docs: update README with APAC expansion note
docs: clarify codebase architecture roadmap
```

---

## 2. Feature Branch + PR (functional/structural changes)

Use **feature branches** and open a **Pull Request** for:

- Adding or modifying API specs (`shared/api_spec.md`)
- Creating new region flows (`china/`, `indonesia/`, `korea/`, etc.)
- Editing workflows (`.github/workflows/`)
- CDN/infra configuration changes

✅ Commit messages should explain **what + why**:

```bash
feat(api): add /order endpoint to API spec
infra(workflows): nightly mock update for indonesia/
```

PRs should include:
- **Title** = concise summary (`feat(api): expand availability schema`)
- **Description** = context, reasoning, and impact.

---

## 3. Major Transitions

For milestone changes (mock → OTA → partner APIs, infra scaling):

- Always branch + PR
- Write extended PR descriptions
- Link back to relevant docs in `/docs/`

---

## 4. General Tips

- Use **imperative tone** (e.g., "add", "update", "fix").
- Group related small changes in one commit.
- Keep commits **atomic** — one logical change per commit.
- When in doubt → branch + PR.

---

## Example Flow

1. Write code/docs.
2. `git checkout -b feat/korea-mock`
3. Commit with message:
   ```bash
   feat(korea): add mock itineraries for Seoul excursions
   ```
4. Push branch and open PR with description.
5. Merge once reviewed or finalized.

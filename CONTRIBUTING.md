# How we work together

## Branches
- `main` always works. Nobody pushes to it directly: every change goes through a pull request.
- One branch per task: `feat/<short-name>`, `fix/<short-name>`, `docs/<short-name>` (e.g. `feat/login-page`).

## Every task, step by step
```bash
git checkout main && git pull              # start from the latest main
git checkout -b feat/<short-name>          # your branch
# ... work, commit small and often ...
git add -A && git commit -m "Add login form"
git push -u origin feat/<short-name>       # then open a pull request on GitHub
```
- Open the pull request early (as a draft if unfinished), link its issue (`Closes #12`).
- One teammate reviews and approves; then **Squash and merge**. The branch is deleted automatically.
- After a merge, everyone runs `git checkout main && git pull` before starting the next task.

## Conflicts
`git checkout <your-branch> && git pull origin main`, fix the marked files, commit, push. If stuck, ask in the team chat before forcing anything.

## Never commit
Passwords, API keys, `.env` files, personal data. Put secrets in `.env` (ignored) and list the names in `.env.example`.

## AI tools
Allowed, but every tool must be written in [docs/AI_TOOLS.md](docs/AI_TOOLS.md): what it was used for.

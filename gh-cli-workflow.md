# GitHub CLI Workflow

Quick reference for common `gh` / git operations.

## Verify Auth

```bash
gh auth status
```

- Shows which accounts are logged in and which is active.
- Active account matters — use `gh auth switch -h github.com -u <username>` to change it if needed.

## Check Remote

```bash
git remote -v
# origin  https://github.com/username/repo.git (fetch)
# origin  https://github.com/username/repo.git (push)
```

## Stage, Commit, Push (Standard Flow)

```bash
# Create/edit files first
git add .
git commit -m "feat: add new skill"
gh auth switch -h github.com -u <username>   # if needed
git push origin main
```

## Verify Push

```bash
# Check for unpushed commits — empty output = all synced
git log origin/main..main

# View repo activity via gh CLI
gh repo view username/repo --activity
```

## Common Pitfalls

- **Wrong active account** — `gh auth status` shows which is active. If push fails with permission denied, check here.
- **No commits yet** — `git log origin/main..main` will error if the local branch has no commits at all. Create content and commit first.
- **Remote mismatch** — Ensure remote URL matches the intended repo before pushing.

## Branches

| Command | Use |
|---------|-----|
| `git checkout -b new-branch` | Create + switch to a new branch |
| `git push -u origin new-branch` | Push with upstream tracking |
| `gh pr create --title "..." --body "..."` | Open PR from current branch |

## See Also

- `gh repo view <owner>/<repo>` — View repo details
- `gh run list` — List recent CI/CD runs

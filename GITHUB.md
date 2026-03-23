# GitHub — first push

This folder is the **qbitOS Iron Line** reference pack. Use it as the contents of **`github.com/qbitOS/qbitos-iron-line`**.

## One-time setup

```bash
cd /Users/tref/dev/projects/qbitos-iron-line

git init
git branch -M main
git remote add origin git@github.com:qbitOS/qbitos-iron-line.git
# or HTTPS: https://github.com/qbitOS/qbitos-iron-line.git

git add -A
git status
git commit -m "docs: Iron Line reference pack (synced from uvspeed)"
git push -u origin main
```

If the remote already has a different history, coordinate with `git pull --rebase origin main` or an empty-repo force policy (org policy).

## After uvspeed changes

See **UPSTREAM.md** for which files to copy from [fornevercollective/uvspeed](https://github.com/fornevercollective/uvspeed), then commit and push.

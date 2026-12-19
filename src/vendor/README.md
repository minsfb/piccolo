# Git placement helper

`git-worktree.mjs` is the portable helper owned by envy's
`assets/agent-assets/skills/implement/scripts/git-worktree.mjs`. It is distributed
here as an exact copy so Piccolo remains independently installable. The helper
uses only Node's standard library and Git, and requires no envy installation.
Do not edit the copy independently.

Canonical source: [envy commit `31ad093`](https://github.com/minsfb/envy/commit/31ad0938df87f7d9f8777308672e6172e8366ba0).
Module SHA-256: `25509b51969f3e2a2949d5796e8f2b76c30a9c49d8be8623bd06022e08435b94`.

Update/check it using:

```sh
node scripts/sync-worktree-helper.mjs --source /path/to/envy/assets/agent-assets/skills/implement/scripts/git-worktree.mjs
node scripts/sync-worktree-helper.mjs --source /path/to/envy/assets/agent-assets/skills/implement/scripts/git-worktree.mjs --check
```

The declarations are Piccolo's TypeScript adapter. Root resolution, ignore
preparation and nesting rejection remain owned by the shared module.
After synchronization, record the canonical source commit and reported module
digest here before committing the vendored update.

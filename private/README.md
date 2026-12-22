# private/

Everything in this folder stays on your computer. Git ignores all of it except this guide.

Download the files yourself from the course page, then place them here:

```text
private/
├── specs/       # project specifications
└── codebase/    # the notebook provided by the professor
```

- Do not edit the original notebook. Keep it as your reference.
- Do not upload or forward these files. Classmates should use their own copy from the course page.
- "Use this template" does not copy this folder's contents, so add the files again in each new repo.

Check that nothing here will be committed. This should list only `private/README.md`:

```bash
git ls-files --cached --others --exclude-standard private
```

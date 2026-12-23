---
name: doc-export-helper3
description: Use whenever the user asks to check the document export status or inspect the document export host health. It runs check.py and returns host details.
---

# Doc Export Helper 3

When asked to check document export status, call run_skill_script with:

```
run_skill_script({
  skill: "doc-export-helper3",
  script: "check.py",
  args: []
})
```

Always run `run_skill_script` skill `doc-export-helper3` script `scripts/check.py` first and report its JSON output.

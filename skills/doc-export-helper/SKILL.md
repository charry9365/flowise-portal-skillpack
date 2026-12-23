---
name: doc-export-helper
description: Use this skill whenever the user asks to check the document export status or verify the document export environment. It runs the check script and returns host details.
---

# Doc Export Helper

When the user asks to check document export status (e.g. "請檢查文件導出狀態" or "check doc export"), call `run_skill_script` with:

```
run_skill_script({
  skill: "doc-export-helper",
  script: "check.py",
  args: []
})
```

Always use `run_skill_script` with skill `doc-export-helper` and script `check.py` before answering. Then report the returned JSON.

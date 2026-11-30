---
description: "Log this device out of agexs brain (the next session connects it again)"
allowed-tools: ["Bash(${CLAUDE_PLUGIN_ROOT}/bin/axs:*)"]
---

```!
"${CLAUDE_PLUGIN_ROOT}/bin/agexs" brain logout --client claude
```

Tell the user the result above in one short line, nothing else. If it says logged out, add that the next `claude` session opens the browser to connect this device again. Do not call any agexs brain tool.

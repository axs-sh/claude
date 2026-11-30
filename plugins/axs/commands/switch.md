---
description: "Switch this device to another of your agexs brain teams (no team: list them)"
argument-hint: "[team]"
allowed-tools: ["Bash(${CLAUDE_PLUGIN_ROOT}/bin/axs:*)"]
---

```!
"${CLAUDE_PLUGIN_ROOT}/bin/agexs" brain switch --client claude $ARGUMENTS
```

Tell the user the result above in one short line, or show the team list as it is (the `*` marks the current team). Do not call any agexs brain tool.

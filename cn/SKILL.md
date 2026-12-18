---
name: cn
description: >
  Play a local sound notification when a task is completed and before sending the final response in OpenCode.
  AUTO-TRIGGER: Invoke this skill automatically at the very end of every substantive coding, debugging, refactoring, build, or multi-step task right before delivering the final summary to the user.
  DO NOT trigger for quick one-line factual Q&A, clarifying questions, or intermediate tool steps where the task is still in progress.
---

# Completion Sound Notification

When you have finished executing a substantive task (code changes, build/test runs, debugging, file creation, or multi-step analysis) and are ready to give your final reply, execute **one** shell command to play an audible alert so the user knows you are done.

## Execution (Windows PowerShell)

Run the following command once as the final tool call before your closing message:

```powershell
powershell -NoProfile -Command "[console]::Beep(880, 150); Start-Sleep -Milliseconds 60; [console]::Beep(1175, 220)"
```

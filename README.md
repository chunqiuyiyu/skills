# Skills

English · [简体中文](README.zh-CN.md)

To install a skill, copy its entire directory into your agent's skills directory.

## [completion-notify](completion-notify/SKILL.md)

For agents with local shell access, including Codex, Claude Code, and OpenCode on Windows, macOS, or Linux. Automatic playback depends on skill activation and local audio support.

```text
Run the tests, fix any failures, and play a sound when done.
```

## [dev-handoff](dev-handoff/SKILL.md)

Two agent sessions sharing the same working directory in Codex, Claude Code, or OpenCode. In two Codex windows, switch sessions at each handoff.

1. Architect — `$dev-handoff Design a retry flow for sign-in timeouts.`
2. Developer at `READY` — `$dev-handoff Execute`
3. Architect at `REVIEW_REQUIRED` — `$dev-handoff Review`

## [project-improvement-review](project-improvement-review/SKILL.md)

Codex with access to the project workspace. Reviews the project without editing files by default.

```text
$project-improvement-review What should I fix before making this repository public on GitHub?
```

## License

[MIT](LICENSE)

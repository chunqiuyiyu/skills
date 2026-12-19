# Skills

[English](README.md) · 简体中文

安装时，将所需技能的整个目录复制到代理工具的技能目录中即可。

## [completion-notify](completion-notify/SKILL.md) · 任务完成提示音

适用于可在 Windows、macOS 或 Linux 上执行本地命令的代理，如 Codex、Claude Code 和 OpenCode。完成任务后能否自动播放提示音，取决于工具是否触发技能以及本机音频支持。

```text
运行测试并修复失败用例，完成后播放提示音。
```

## [dev-handoff](dev-handoff/SKILL.md) · 开发任务交接

适用于共享同一工作目录的两个代理会话，可使用 Codex、Claude Code 或 OpenCode。以两个 Codex 窗口为例，按交接状态切换窗口。

1. 架构师窗口输入 `$dev-handoff 设计登录超时后的重试功能`。
2. 状态为 `READY` 后，在开发者窗口输入 `$dev-handoff 执行`。
3. 状态为 `REVIEW_REQUIRED` 后，回到架构师窗口输入 `$dev-handoff 审查`。

## [project-improvement-review](project-improvement-review/SKILL.md) · 项目改进审查

适用于能访问项目工作区的 Codex 会话。默认只审查，不修改文件。

```text
$project-improvement-review 这个项目准备在 GitHub 上开源，还有哪些问题需要处理？
```

## 许可

[MIT](LICENSE)

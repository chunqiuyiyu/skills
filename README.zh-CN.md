# Skills

[English](README.md) · 简体中文

面向 Codex 的技能集合。每个技能都可以单独安装。

## [pir](pir/SKILL.md) · 项目改进审查

交付前还有哪些问题值得修？什么时候可以停止优化？

`pir` 会结合项目目标、代码和可用的测试结果，从产品功能、交互体验和工程质量等方面查找改进机会。默认只审查，不修改文件。报告优先列出交付阻塞项（P0）和最多三项值得优先实施的改进（P1），并说明如何验证。证据不足的事项会单独标明。

## 安装

克隆仓库或[下载 ZIP](https://github.com/chunqiuyiyu/skills/archive/refs/heads/main.zip) 并解压。在仓库根目录打开终端，按系统选择一组命令。若已安装同名技能，请先检查本地版本。

### Windows PowerShell

```powershell
$skills = Join-Path $HOME '.codex/skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
if (Test-Path "$skills/pir") { throw 'pir 已存在，请先检查现有版本' }
Copy-Item -Recurse ./pir "$skills/pir"
```

### macOS / Linux

```sh
mkdir -p ~/.codex/skills
if [ -e ~/.codex/skills/pir ]; then
  echo 'pir 已存在，请先检查现有版本'
else
  cp -R ./pir ~/.codex/skills/pir
fi
```

如果自定义了 `CODEX_HOME`，请将上述命令中的 `~/.codex` 或 `$HOME/.codex` 换成对应目录。安装后重启 Codex，在要审查的项目中输入以下任一请求。

## 调用示例

默认使用提问的语言回复，也可以指定报告语言。

```text
$pir 这个项目准备在 GitHub 上开源，还有哪些问题需要处理？
```

```text
$pir 只审查移动端结账流程，重点检查付款失败后能否重试。
```

## 审查结果示例

以下为虚构的结账流程示例。

> **建议先修复付款失败后无法重试的问题。** 验证用户能在原页面重新付款后，即可结束本轮优化。
>
> [P0] **恢复付款按钮** — 在 `Checkout.tsx:48`，请求超时后按钮一直处于禁用状态。将提交状态的重置移到 `finally` 中。模拟首次请求超时，确认按钮恢复可用，重试时只发出一次新请求。

## 许可

[MIT](LICENSE)

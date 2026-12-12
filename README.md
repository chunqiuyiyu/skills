# Skills

English · [简体中文](README.zh-CN.md)

A collection of skills for Codex. Install each skill separately.

## [pir](pir/SKILL.md) · Project improvement review

What should you fix before shipping? When is it safe to stop polishing?

`pir` reviews your project against its goals, code, and available test results. It looks for problems in product behavior, usability, and engineering quality. By default, it leaves your files untouched.

The report lists release blockers (P0), recommends up to three high-value improvements (P1), and explains how to verify each fix. It flags anything that still needs evidence.

## Install pir

[Download the ZIP](https://github.com/chunqiuyiyu/skills/archive/refs/heads/main.zip) and extract it, or clone the repository. Open a terminal in the folder containing this README. The commands below preserve any existing installation.

### Windows PowerShell

```powershell
$skills = Join-Path $HOME '.codex/skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
if (Test-Path "$skills/pir") { throw 'pir already exists. Check your installation before replacing it.' }
Copy-Item -Recurse ./pir "$skills/pir"
```

### macOS / Linux

```sh
mkdir -p ~/.codex/skills
if [ -e ~/.codex/skills/pir ]; then
  echo 'pir already exists. Check your installation before replacing it.'
else
  cp -R ./pir ~/.codex/skills/pir
fi
```

If you use a custom `CODEX_HOME`, substitute that directory for `$HOME/.codex` or `~/.codex` above. Restart Codex and open the project you want to review.

## Try it

`pir` replies in the language of your request unless you specify another language.

```text
$pir What should I fix before making this repository public on GitHub?
```

```text
$pir Review only the mobile checkout flow. Can users retry a failed payment?
```

## Example review

For a fictional checkout app, the second prompt might produce this report.

> **Fix payment retries before shipping.** Once users can retry on the same screen after a timeout, you can stop this round of changes.
>
> [P0] **Re-enable the payment button** — At `Checkout.tsx:48`, the button stays disabled after a timeout. Reset the submission state in a `finally` block. Simulate a timeout, confirm the button becomes active, and verify that retrying sends exactly one new request.

## License

[MIT](LICENSE)

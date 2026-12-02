# Design with intent

A personal Codex skill for designing websites, dashboards, charts, and visual reports around their content and the user's task. It guides visual choices, preserves supplied data, and calls for checking the rendered result.

Use it to create a design or refine an existing one. The skill respects your brand, framework, and requested scope, including small changes to an existing interface.

## Install

Choose one installation method. If you already have `design-with-intent` installed, keep one copy to avoid duplicate skills.

### Install with Codex

Enter this request in Codex:

```text
$skill-installer Install https://github.com/Khanlatttddd/design-with-intent from the repository root as design-with-intent. Use the archive download method (--method download) to include agents/ and references/.
```

If archive downloads are unavailable, use the Git commands in the next section.

### Install with Git

Install Git, then run the commands for your operating system. The destination folder must not already exist.

#### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path (Join-Path $HOME '.agents/skills') | Out-Null
git clone https://github.com/Khanlatttddd/design-with-intent.git (Join-Path $HOME '.agents/skills/design-with-intent')
```

#### macOS and Linux

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Khanlatttddd/design-with-intent.git "$HOME/.agents/skills/design-with-intent"
```

For a project installation, copy `SKILL.md`, `agents/`, and `references/` into `.agents/skills/design-with-intent/` inside that project. Keep the directory structure intact.

Start a new Codex turn after installation. If the skill doesn't appear, restart Codex. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for skill discovery and configuration.

## Use

Include `$design-with-intent` in your request, followed by the task and any content, data, or existing files the design needs.

```text
$design-with-intent Refine this homepage around our repair services and prices. Keep the existing booking link and brand colors.
```

```text
$design-with-intent Turn this monthly sales data into a readable dashboard. Preserve the values and check the chart labels at the final display size.
```

The skill also supports design reviews. Ask for a review only to receive findings and proposed fixes without file changes.

## Package contents

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Design direction, scope, and verification instructions |
| [agents/openai.yaml](agents/openai.yaml) | Codex display name and short description |
| [references/web-and-interfaces.md](references/web-and-interfaces.md) | Layout, hierarchy, interaction, and accessibility checks |
| [references/charts-and-data.md](references/charts-and-data.md) | Chart selection, data accuracy, and export checks |

For dashboard work, the skill reads both references. Other design skills are optional. Rendering and interaction checks depend on the tools available in your Codex session.

## License

MIT. See [LICENSE](LICENSE).

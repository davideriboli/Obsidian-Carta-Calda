# Contributing to Carta Calda

Thank you for your interest in improving **Carta Calda**. Bug reports, visual contrast fixes, and focused pull requests are welcome.

## Reporting Bugs & Visual Issues

Before opening an issue, please verify that:

1. **Base color scheme** is set to **Light** (**Settings → Appearance**). Carta Calda is a light-only theme.
2. The issue still occurs with other CSS snippets temporarily disabled.

When opening an issue on [GitHub Issues](https://github.com/davideriboli/Obsidian-Carta-Calda/issues), please include:

- Your **Obsidian version** and **operating system** (Linux, macOS, Windows, or mobile).
- A **screenshot** showing the visual defect or contrast issue.
- The **plugin name**, if the issue occurs inside a specific community plugin view.
- Steps to reproduce the issue.

## Testing Changes Locally

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Obsidian-Carta-Calda.git
   ```
2. Open a test or Sandbox vault in Obsidian and copy `manifest.json` and `theme.css` into:
   ```text
   <test-vault>/.obsidian/themes/Carta Calda/
   ```
3. Select **Carta Calda** under **Settings → Appearance → Themes** in **Light** mode.
4. Edit `theme.css` and reload Obsidian (or re-select the theme) to verify your changes across reading view, live preview, sidebars, tabs, callouts, code blocks, tables, and graph view.

## Style & Design Guidelines

Pull requests should preserve the design goals of **Carta Calda**:

- **Design identity:** maintain the low-eye-strain warm paper palette (`#f8f5ef` / `#f4f1ea`), parchment sidebars (`#ece8de`), warm charcoal chrome (`#2b2a27`), and slate-blue accent (`#3d5a6c`).
- **CSS variables first:** override Obsidian's built-in CSS custom properties whenever possible instead of targeting fragile DOM structures.
- **No `!important`:** resolve cascade conflicts with clean selector specificity so users can still customize the theme with CSS snippets.
- **Offline-first & zero network calls:** do not load external fonts, images, or remote assets in `theme.css`, in compliance with Obsidian's Developer Policies.

## Submitting a Pull Request

1. Create a focused branch from `main` (for example `fix/callout-border-contrast`).
2. Keep changes minimal and scoped to a single fix or improvement.
3. Do not bump `version` in `manifest.json` unless asked—releases are managed by the maintainer.
4. Include **before and after screenshots** in the PR description for any visual change.

## License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](LICENSE).

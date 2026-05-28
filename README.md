# nousphera
Human/AI collaboration tool

## Template registry

This repository also serves as a **Nousphera template registry** — the source the
app's **Template Picker → Registry** tab reads from.

- `index.json` (repo root) lists the installable templates.
- Each template is a Markdown file with a `type: template` frontmatter schema under `templates/`.

### Test fixtures

| Template | Purpose |
|----------|---------|
| `benign-template` | Happy-path install — no injection content. |
| `malicious-template` | Contains **inert** prompt-injection text; trips the Defender pre-install scan, so install is blocked unless explicitly overridden. |
| `system-flag-template` | Declares `system: true`; verifies the install pipeline strips it before writing (SECU-05). |

### Use it in the app

Settings → Registries → add `https://github.com/alun1990/nousphera`, enable the
registry master switch, then open Template Picker → Registry.

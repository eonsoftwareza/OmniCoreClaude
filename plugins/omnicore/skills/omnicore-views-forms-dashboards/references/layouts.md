# OmniCore layouts

Forms and dashboards place their components in the **zones** of a built-in layout. A zone's share of its row's width
is 1 unless noted. On narrow screens, zones wrap onto new lines.

| Id | Name | Rows of zones |
|---|---|---|
| `one-column` | One column | `main` |
| `two-columns` | Two columns | `left`, `right` |
| `three-columns` | Three columns | `left`, `middle`, `right` |
| `header-two-columns` | Header and two columns | `header` / `left`, `right` |
| `two-over-three` | Two over three | `top-left`, `top-right` / `bottom-left`, `bottom-middle`, `bottom-right` |
| `main-sidebar` | Main and sidebar | `main` (twice as wide), `sidebar` |
| `header-main-sidebar` | Header, main and sidebar | `header` / `main` (twice as wide), `sidebar` |
| `header-two-columns-footer` | Header, two columns and footer | `header` / `left`, `right` / `footer` |

`GET /api/forms/layouts` returns them with their zones (`id`, `label`, `span`).

- A **form's** layout is chosen when it's made and can't change.
- On a **dashboard**, each part's height comes from the default size in its manifest.

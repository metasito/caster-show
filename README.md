# Caster Show website

The public website of Caster Show: home, support, privacy policy and legal notice, in English, German, French, Italian and Spanish. Served by GitHub Pages (Jekyll) from the `main` branch at <https://metasito.github.io/caster-show/>.

## Before the app goes live

Everything the owner fills in is at the top of `_config.yml`:

| Value | What it is |
|---|---|
| `support_email` | The support address shown on the support, privacy and legal pages |
| `developer_name` | The developer's name as on the App Store |
| `postal_address` | The postal address (one line) |
| `app_store_url` | The App Store link; while empty, no badge is shown |
| `privacy_date` | The date of the privacy policy, per language; change it when the policy changes |

## Layout

- `index.md`, `support.md`, `privacy.md`, `legal.md`: English. The same four files under `de/`, `fr/`, `it/`, `es/`.
- `_layouts/`, `_includes/`, `assets/site.css`: the design. No scripts, no external resources, no cookies.
- `_data/ui.yml`: the navigation's words in each language.

Pages of the same kind share a `ref` in their front matter; the language switch and the `hreflang` tags come from it.

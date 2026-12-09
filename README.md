# Malagasy Library

An open, growing library for writing Malagasy (teny malagasy) correctly and naturally: a
dictionary with the forms to prefer, a tech glossary, and spelling, grammar, style and loanword
rules — each one backed by a source or by real corrections.

Une bibliothèque ouverte pour écrire le malgache correctement et naturellement : dictionnaire,
glossaire technique et règles, chacune justifiée par une source ou par de vraies corrections.

## Layout

| Folder | Content |
|---|---|
| `dictionary/*.tsv` | one term per row: `mg`, `en`, `fr`, `domain`, `note`, `source`, `status`, `added` |
| `rules/*.md` | spelling, grammar, style, loanwords — one rule per bullet with a ✗ → ✓ example |
| `corrections/YYYY-MM.tsv` | every before → after correction, the evidence the rules come from |

`status`: `verified` (confirmed by a reference dictionary), `learned` (chosen by a native
speaker's correction), `proposed` (seen in use, not yet confirmed).

## Use it

The files are plain TSV and Markdown: read them from any tool, script or app. With Claude Code,
the `malagasy` skill of [ck-tools](https://github.com/ckandrinirina/ck-tools) checks Malagasy
text against this library and adds what it learns from your corrections.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY-SA 4.0](LICENSE) — free to use, share and adapt, with attribution, under the same license.

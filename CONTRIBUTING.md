# Adding a project

A project belongs here if it is public and either formalises the law of a real jurisdiction in a form a machine can check, or is a framework or tool for doing so. Empty repositories and plain collections of legal text are left out, and so are forks unless they are substantially changed; a listed fork says so in its description.

1. Add one entry to `registry.json`:

   ```json
   {"repo": "owner/name", "section": "jurisdiction", "region": "Europe", "jurisdiction": "Spain", "covers": "Statutes from the BOE"}
   ```

   - `section`: `jurisdiction`, `framework`, `tool`, `approach` or `list`.
   - `region` and `jurisdiction`: for `jurisdiction` entries only. Write a state or city as `Country: Place`. Law no longer in force goes under the region `Historical`.
   - `covers`: what it formalises, in under 15 words.
   - `method`: only when it is not Lean 4, such as `"Catala"` or `"Rocq"`.
   - For a project not on GitHub, give `"url"` (its full address) instead of `"repo"`.
2. Run `python tools/check.py`, which checks the registry, then open a pull request that changes `registry.json` only.

Leave `README.md`, `data/stats.json` and `docs/index.html` alone: they are rebuilt from `registry.json` after each merge.

To change how your project is described, edit its entry the same way.

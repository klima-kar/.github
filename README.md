# .github

Wspólne pliki organizacji klima-kar.

- `pull_request_template.md`: opis PR, GitHub podstawia go w każdym repo bez własnego.
- [`repo-template/`](repo-template/): zasady i CI dla repo bez kontenera. Projekty z kontenerem i wdrożeniem mają osobny szablon w `infra` (`devbox/template/`).

## Nowe repo z szablonu

1. `cp -rT repo-template <repo>`, zamień `PROJECT` i `<…>` w `AGENTS.md`, `pyproject.toml` i `package.json`.
2. `uv lock`; gdy jest JavaScript, także `npm install`, a gdy go nie ma, usuń `package.json`, `.prettierrc.json`, blok `npm` w `dependabot.yml` i krok `setup-node`.
3. Napisz pierwszy test w `tests/` i uruchom `bin/verify`. Bez testów kończy się błędem.

## Istniejące repo

- Najpierw samo formatowanie (`bin/verify format`), dopiero potem zmiany ręczne. Wtedy da się sprawdzić, że formatowanie nic nie zmieniło: Python po `ast.dump`, JavaScript po minifikacji `esbuild`.
- Testy i skrypty, które czytają kod wyrażeniem regularnym, po formatowaniu przestają trafiać i mogą być zielone, nic nie sprawdzając. Każdemu dodaj warunek, że coś znalazł.
- Komentarze usuwaj, nie przepisuj na `WHY:`. Zostaje tylko pułapka, której kod nie pokazuje.
- `CLAUDE.md` usuń: gdy jest w repo, Claude Code nie czyta `AGENTS.md`.

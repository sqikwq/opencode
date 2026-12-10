# opencode config

Konfiguracja OpenCode z tego urządzenia: ustawienia globalne, CLI oraz agenci (tryby).

## Zawartość

```
.
├── opencode.json        # główny config: model, permisje, pluginy, MCP
├── cli.json             # ustawienia interfejsu (motyw, sesja, diffy)
├── service.json         # LOKALNY, ignorowany przez git (hasło + tokeny)
├── service.example.json # szablon service.json bez sekretów
└── agents/
    ├── orchestrator.md  # tryb primary: planuje i deleguje do subagentów
    ├── implementer.md   # subagent: implementuje zmiany
    ├── reviewer.md      # subagent: przegląd kodu (bez edycji i shella)
    └── tester.md        # subagent: uruchamia testy i analizuje wyniki
```

## Instalacja

Skopiuj pliki do katalogu konfiguracji OpenCode:

```bash
cp opencode.json cli.json ~/.config/opencode/
cp -r agents ~/.config/opencode/
```

Następnie utwórz `~/.config/opencode/service.json` na bazie `service.example.json`
i uzupełnij hasło oraz `GITHUB_PERSONAL_ACCESS_TOKEN`.

`opencode.json` odwołuje się do tokena przez `{env:GITHUB_PERSONAL_ACCESS_TOKEN}`,
więc sekret nie musi (i nie powinien) znajdować się w samym pliku configu.

## Agenci

| Agent | Tryb | Model | Rola |
|---|---|---|---|
| `orchestrator` | primary | `opencode-go/deepseek-v4.1-flash` | planuje, deleguje, scala wyniki; brak prawa edycji |
| `implementer` | subagent | `opencode-go/deepseek-v4.1-flash` | zmiany w kodzie, nowe pliki, refaktoryzacje |
| `reviewer` | subagent | `opencode-go/glm-5.3` | przegląd diffu, ryzyka, brakujące testy |
| `tester` | subagent | `opencode-go/mimo-v2.6-flash` | uruchamia testy, analizuje wyniki |

Orkiestrator może wywoływać wyłącznie `implementer`, `reviewer` i `tester`
(pozostałe subagenty są zablokowane przez permisje).

## Uwaga

Repozytorium nie zawiera żadnych sekretów. Plik `service.json` jest w `.gitignore`,
a w repo znajduje się tylko jego wersja przykładowa.

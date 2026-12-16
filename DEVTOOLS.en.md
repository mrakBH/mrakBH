# 10 checks for development and CI

[Profile](README.en.md) · [Русский](DEVTOOLS.md) · [ZASLON library](https://zelon.org/library/)

Pick a problem, download the ZIP and run the command in the extracted tool directory. Each tool uses Python 3.10+ and the standard library. The included `SKILL.md` gives a coding agent instructions in Russian.

The examples deliberately trigger a finding. Each prints JSON and exits with `1`. A clean run returns `0`. Invalid input or invocation returns `2`. Run `python3 -m unittest -v` for the test suite.

## Before merging

| Question | Code and ZIP | Example command |
| --- | --- | --- |
| Which environment variables are missing in staging? | [env-check](https://github.com/mrakBH/zaslon-env-check) · [ZIP](https://zelon.org/downloads/library/zaslon-env-check-1.zip) | `python3 run.py examples/template.env examples/staging.env` |
| Which dependency gained an install script? | [lock-diff](https://github.com/mrakBH/zaslon-lock-diff) · [ZIP](https://zelon.org/downloads/library/zaslon-lock-diff-1.zip) | `python3 run.py examples/before.json examples/after.json` |
| Which agent calls need to change after an MCP upgrade? | [mcp-check](https://github.com/mrakBH/zaslon-mcp-check) · [ZIP](https://zelon.org/downloads/library/zaslon-mcp-check-1.zip) | `python3 run.py examples/v1.json examples/v2.json` |
| Which translation lost a placeholder? | [locale-check](https://github.com/mrakBH/zaslon-locale-check) · [ZIP](https://zelon.org/downloads/library/zaslon-locale-check-1.zip) | `python3 run.py examples/en.json examples/ru.json` |

## Site release

| Question | Code and ZIP | Example command |
| --- | --- | --- |
| Which links reach the page but miss the section? | [route-check](https://github.com/mrakBH/zaslon-route-check) · [ZIP](https://zelon.org/downloads/library/zaslon-route-check-1.zip) | `python3 run.py examples/site` |
| Does client-side navigation change the canonical? | [head-check](https://github.com/mrakBH/zaslon-head-check) · [ZIP](https://zelon.org/downloads/library/zaslon-head-check-1.zip) | `python3 run.py examples/source.html examples/dom.html` |
| Which files disappeared and how much did the build grow? | [build-diff](https://github.com/mrakBH/zaslon-build-diff) · [ZIP](https://zelon.org/downloads/library/zaslon-build-diff-1.zip) | `python3 run.py examples/old examples/new --keep downloads/manual.txt` |
| Does text still meet the chosen contrast threshold? | [contrast-check](https://github.com/mrakBH/zaslon-contrast-check) · [ZIP](https://zelon.org/downloads/library/zaslon-contrast-check-1.zip) | `python3 run.py examples/palette.json` |

## Video production

| Question | Code and ZIP | Example command |
| --- | --- | --- |
| Where do beats fall at 30000/1001 fps? | [beat-grid](https://github.com/mrakBH/zaslon-beat-grid) · [ZIP](https://zelon.org/downloads/library/zaslon-beat-grid-1.zip) | `python3 run.py examples/markers.json` |
| Which captions overlap or run too fast? | [caption-check](https://github.com/mrakBH/zaslon-caption-check) · [ZIP](https://zelon.org/downloads/library/zaslon-caption-check-1.zip) | `python3 run.py examples/overlap.vtt` |

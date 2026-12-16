# 10 проверок для разработки и CI

[Профиль](README.md) · [English](DEVTOOLS.en.md) · [Библиотека ZASLON](https://zelon.org/library/)

Выбери задачу и скачай ZIP. Распакуй его и запусти команду в каталоге инструмента. Понадобится Python 3.10 или новее. Для подключения к агенту в каждом архиве есть `SKILL.md`.

Примеры намеренно содержат ошибку. Команда вернёт JSON и код `1`. Код `0` означает успешную проверку, `2` — проблему с запуском или форматом данных. Для тестов запусти `python3 -m unittest -v`.

## Ветка перед слиянием

| Задача | Код и ZIP | Команда для примера |
| --- | --- | --- |
| Каких переменных не хватает на стенде? | [env-check](https://github.com/mrakBH/zaslon-env-check) · [ZIP](https://zelon.org/downloads/library/zaslon-env-check-1.zip) | `python3 run.py examples/template.env examples/staging.env` |
| У какого пакета появился установочный скрипт? | [lock-diff](https://github.com/mrakBH/zaslon-lock-diff) · [ZIP](https://zelon.org/downloads/library/zaslon-lock-diff-1.zip) | `python3 run.py examples/before.json examples/after.json` |
| Какие вызовы агента надо обновить после смены сервера? | [mcp-check](https://github.com/mrakBH/zaslon-mcp-check) · [ZIP](https://zelon.org/downloads/library/zaslon-mcp-check-1.zip) | `python3 run.py examples/v1.json examples/v2.json` |
| Где при переводе пропала подстановка? | [locale-check](https://github.com/mrakBH/zaslon-locale-check) · [ZIP](https://zelon.org/downloads/library/zaslon-locale-check-1.zip) | `python3 run.py examples/en.json examples/ru.json` |

## Сборка сайта

| Задача | Код и ZIP | Команда для примера |
| --- | --- | --- |
| Где ссылка открывает страницу, но теряет раздел? | [route-check](https://github.com/mrakBH/zaslon-route-check) · [ZIP](https://zelon.org/downloads/library/zaslon-route-check-1.zip) | `python3 run.py examples/site` |
| Меняется ли canonical после перехода внутри сайта? | [head-check](https://github.com/mrakBH/zaslon-head-check) · [ZIP](https://zelon.org/downloads/library/zaslon-head-check-1.zip) | `python3 run.py examples/source.html examples/dom.html` |
| Куда пропал ZIP и на сколько выросла сборка? | [build-diff](https://github.com/mrakBH/zaslon-build-diff) · [ZIP](https://zelon.org/downloads/library/zaslon-build-diff-1.zip) | `python3 run.py examples/old examples/new --keep downloads/manual.txt` |
| Остаётся ли текст читаемым на полупрозрачном фоне? | [contrast-check](https://github.com/mrakBH/zaslon-contrast-check) · [ZIP](https://zelon.org/downloads/library/zaslon-contrast-check-1.zip) | `python3 run.py examples/palette.json` |

## Видео и монтаж

| Задача | Код и ZIP | Команда для примера |
| --- | --- | --- |
| На какие кадры поставить акценты при 29,97 fps? | [beat-grid](https://github.com/mrakBH/zaslon-beat-grid) · [ZIP](https://zelon.org/downloads/library/zaslon-beat-grid-1.zip) | `python3 run.py examples/markers.json` |
| В каких местах субтитры пересекаются или мелькают? | [caption-check](https://github.com/mrakBH/zaslon-caption-check) · [ZIP](https://zelon.org/downloads/library/zaslon-caption-check-1.zip) | `python3 run.py examples/overlap.vtt` |

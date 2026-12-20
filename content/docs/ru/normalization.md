---
title: Нормализация Markdown
description: Python-скрипты для проверки формул, ссылок и отступов у вставок.
priority: 40
---

Небольшие Python-скрипты, которые проверяют и форматируют Markdown-заметки перед сборкой сайта на Quartz.

Для некоторых возможностей Markdown (например, для формул) Quartz требует соблюдения определённых синтаксических правил. Эти скрипты гарантируют их выполнение без использования дополнительных npm-зависимостей.

## Стандартный запуск

Запускайте проверки из корневой папки репозитория:

```bash
# Проверить заметки без изменения файлов
python scripts/main.py --check

# Исправить заметки на месте
python scripts/main.py
```

Передайте параметр `--root ПУТЬ`, если ваши заметки находятся вне папки `content` по умолчанию:

```bash
python scripts/main.py --check --root my-notes
```

## Запуск отдельных скриптов

Вы можете запустить определенные скрипты через `main.py`, указав их имена в командной строке. Они выполнятся в стандартном порядке (`ensure_blank_after_embed` -> `convert_links` -> `check_math`):

```bash
# Проверить только формулы и относительность ссылок
python scripts/main.py --check check_math convert_links

# Исправить только отступы у вставок
python scripts/main.py ensure_blank_after_embed
```

Или вызовите отдельные скрипты напрямую:

```bash
python scripts/ensure_blank_after_embed.py [--check] [--root ПУТЬ]
python scripts/convert_links.py [--check] [--apply-all] [--root ПУТЬ]
python scripts/check_math.py [--check] [--root ПУТЬ]
```

## Что делает каждый скрипт

### ensure_blank_after_embed.py

Вставляет пустую строку после одиночных вставок изображений или заметок (`![alt](path)` или `![[note]]`), чтобы окружающий текст корректно рендерился во всех парсерах Markdown. Сохраняет префиксы цитат внутри блоков `>`.

### convert_links.py

Преобразует вики-ссылки Obsidian (`[[note]]`, `![[image.png]]`) в относительные Markdown-ссылки с явным расширением `.md` у заметок (`[note](note.md)`, `![image.png](image.png)`). Существующие относительные ссылки без расширения дополняются, если Markdown-файл найден; отсутствующие или неоднозначные цели выводятся с номером строки, и файлы не изменяются.

### check_math.py

Парсер `remark-math` распознаёт формулы в отдельных блоках только тогда, когда разделитель `$$` находится на отдельной строке. Скрипт переносит `$$` на отдельные строки, удаляет лишние пробелы внутри формул (`$a + b$`) и сообщает о незакрытых блоках или математических выражениях в заголовках.

> [!tip] Добавление собственного скрипта
> Вы можете легко добавить свой скрипт в пайплайн:
> 1. Создайте Python-файл в `scripts/` (например, `check_custom.py`).
> 2. Используйте `import utils` для доступа к общим утилитам, таким как `markdown_files(root)` или `display_path(path)`.
> 3. Добавьте имя скрипта и его команду в словарь `SCRIPTS` в файле `scripts/main.py`.
>
> Примечание: пожалуйста, пишите комментарии в коде только на английском языке.

## Локальные проверки и GitHub Actions

Запустите проектные проверки из корня репозитория:

```bash
python scripts/main.py --check
python -m unittest discover -s scripts/tests -t .
```

В GitHub Actions workflow `.github/workflows/quality.yml` проверяет нормализацию и тесты скриптов, а на pull request дополнительно собирает Quartz. Workflow `.github/workflows/deploy.yml` только собирает и публикует сайт из `main`; он не изменяет файлы и не создаёт коммиты.

### Продвинутым пользователям

В подготовленном `quality.yml` также есть закомментированные jobs для [`editorconfig-checker`](https://github.com/editorconfig-checker/editorconfig-checker) и [Lychee](https://github.com/lycheeverse/lychee). Раскомментируйте нужный job после установки или настройки соответствующего инструмента. [`rumdl`](https://github.com/rvben/rumdl) намеренно не настроен в шаблоне: если нужен Markdown-линтер, создайте `.rumdl.toml` под свой Vault.

Lychee необязателен. Скачайте его из [официальных релизов репозитория](https://github.com/lycheeverse/lychee/releases), затем раскомментируйте job `links` в `.github/workflows/quality.yml`, чтобы включить проверку URL, локальных путей, редиректов и якорей. Его настройки находятся в `lychee.toml`.

### Проверка нормализации

CI завершится ошибкой, если заметки не соответствуют каноничному формату. Исправление выполняется локально и коммитится вручную:

```bash
python scripts/main.py
python scripts/main.py --check
```

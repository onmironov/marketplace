# Изменения Editor

## 21 декабря 2026 года · ZIP для личного ChatGPT

Добавлен [готовый архив Editor 0.1.14](packaging/chatgpt/Editor-0.1.14.zip) с обоими манифестами. Самостоятельная сборка больше не нужна. Версия каталога Codex остаётся 0.1.0.

## 18 декабря 2026 года · 0.1.0 · MVP

Первый выпуск в ONOV Marketplace под тегом `editor-v0.1.0`. Доступны 14 режимов, работа без Drive и необязательные настройки в Drive. Личная версия ChatGPT 0.1.14 имеет отдельную нумерацию. [Проверка распространения](tests/distribution.md).

После выпуска добавлены [порядок обновления с тега Mentor](docs/INSTALLATION.md#обновление-с-тега-mentor) и результаты установки по HTTPS. Тег и инструкции скилла не менялись.

## 18 декабря 2026 года · E11

В личной сборке ChatGPT 0.1.14 и локальном Editor 0.1.0 добавлена сверка научных терминов после упрощения. При проверке фактов Editor отделяет четыре допустимых статуса от объяснений и выносит мнения за таблицу. [Повторная проверка](tests/acceptance.md).

Добавлены [быстрый старт](README.md), [установка](docs/INSTALLATION.md), [руководство](docs/USER_GUIDE.md), копия MIT и [сводная приёмка](tests/acceptance.md).

## 18 декабря 2026 года · E10

Добавлены [правила для копий и точечных правок Google Docs](skills/editor/references/storage/documents.md) и [сценарии A08–A09](tests/documents.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.13.

## 17 декабря 2026 года · E09

Добавлены [правила необязательного хранения](skills/editor/references/storage/drive.md), пять шаблонов Markdown с YAML и [проверки](tests/storage.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.12.

## 16 декабря 2026 года · E08

Добавлены [правила чтения и точечной правки](skills/editor/references/input/materials.md) и [проверки форматов](tests/materials.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.11.

## 16 декабря 2026 года · E07

Добавлены [авторские стили](skills/editor/references/modes/voice.md), [словарь, шаблоны и переносимая карточка](skills/editor/references/core/preferences.md) и [проверка переключения](tests/style.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.10.

## 16 декабря 2026 года · E06

Добавлены [анализ и сравнение](skills/editor/references/modes/review.md), [проверка фактов](skills/editor/references/modes/facts.md) и [проверки на синтетических материалах](tests/review.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.9.

## 16 декабря 2026 года · E05

Добавлены [адаптация и перевод](skills/editor/references/modes/language.md), [12 жанров](skills/editor/references/core/genres.md) и [проверки на трёх языках и смешанном материале](tests/languages.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.7.

## 16 декабря 2026 года · E04

Добавлены [режим «Очеловечить»](skills/editor/references/modes/natural.md), [редакторские источники](skills/editor/references/core/sources.md) и [шесть проверок](tests/natural.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.5.

## 16 декабря 2026 года · E03

Добавлены [написание и переписывание](skills/editor/references/modes/writing.md), [пять способов правки](skills/editor/references/modes/revision.md) и [проверки](tests/writing.md). Обновлены локальная сборка Codex 0.1.0 и личный ChatGPT 0.1.4.

## 16 декабря 2026 года · E02

Добавлены [правила выбора действия](skills/editor/references/core/request.md), три глубины правки, четыре формата ответа и [проверки на одном письме](tests/request.md). В Codex сохранена версия разрабатываемого MVP 0.1.0. В личном ChatGPT после промежуточного обновления 0.1.1 восстановлены исходные метаданные в 0.1.2.

## 16 декабря 2026 года · 0.1.0 · E01

Подготовлены локальный пакет Codex и приватный пакет ChatGPT с общей инструкцией для правки, сокращения и подготовки черновиков. Для работы с текстом из сообщения внешние подключения не нужны. [Протокол установки](tests/install.md).

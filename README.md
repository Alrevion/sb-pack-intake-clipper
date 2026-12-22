# sb-pack-intake-clipper

Содержит правила и шаблон для сохранения исходного клипа или заметки в `raw/<domain>/` без облачной обработки и автоматического извлечения текста.

`extraction: none` означает, что пак только помогает разложить исходник по папкам. Он не скачивает страницы, не транскрибирует аудио и не преобразует содержимое автоматически.

## Что установится

- `plugins/intakes/sb-intake-clipper/` — манифест, права доступа и правила intake;
- `templates/clipper/raw-note.md` — шаблон исходной заметки с полями source и original content.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-intake-clipper /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-intake-clipper /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Сохраните исходный клип или заметку в `raw/<domain>/`, используя `raw-note.md` как шаблон.
2. Затем попросите агента подготовить черновики `seed`/`observed` в `staging/` для ручной проверки.
3. Не помещайте в пак пароли, токены, ключи, credentials или персональные данные.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Сначала сохраните оригинал без изменений в `raw/<domain>/`.
- Облачное extraction запрещено; локальная обработка возможна только после сохранения оригинала и с разрешения владельца.
- Черновики `seed` и `observed` кладите в `staging/` для проверки.
- Никогда не создавайте из этого intake атомы с `verified`.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).

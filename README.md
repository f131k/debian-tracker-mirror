# Debian Security Tracker Mirror

Автоматическое зеркало [Debian Security Tracker](https://security-tracker.debian.org/tracker/data/json).

Обновляется каждые 6 часов через GitHub Actions. Данные публикуются как GitHub Release asset (`tracker.json.gz`).

## Использование

```bash
# Скачать свежий дамп
curl -fsSL https://github.com/OWNER/REPO/releases/download/latest/tracker.json.gz \
  | gunzip > tracker.json
```

```bash
# Использовать в debian_cve_daily.py
python3 debian_cve_daily.py \
  --tracker-mirror OWNER/REPO \
  --cve-source cveproject \
  --packages-file my_packages.txt
```

## Структура релизов

- `latest` — floating-тег, всегда указывает на последний дамп
- `tracker-YYYY-MM-DD-XXXXXXXXXXXX` — конкретный снимок (тег содержит дату и первые 12 символов SHA256)

## Частота обновления

| Время UTC | Запуск |
|-----------|--------|
| 00:00 | ✓ |
| 06:00 | ✓ |
| 12:00 | ✓ |
| 18:00 | ✓ |

Если данные не изменились с предыдущего запуска — новый релиз не создаётся.

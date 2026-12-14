# Halyk vs Kaspi: why the app loses (Systemic Analysis)

> Портфолио-проект: системный анализ того, почему мобильное приложение Halyk Bank проигрывает в конкуренции суперприложению Kaspi.kz.
> Термины на английском, объяснения на русском. Только публичные данные (outside-in).

## Executive Summary (one page)

> _Заполняется в последнюю очередь, после блоков 1–4._

| | |
|---|---|
| **Problem** | _Почему у Halyk ниже вовлечённость и доля «главного приложения» при сопоставимой клиентской базе?_ |
| **Key findings** | _3–5 ключевых выводов с ссылками на блоки_ |
| **Root causes** | _Системные причины (не симптомы UX)_ |
| **Value at stake** | _Оценка потерь из `04-value-loss-model`, диапазон и ключевые допущения_ |
| **Recommendations** | _Что менять в первую очередь и почему_ |

## Structure / Структура

| Folder | Что внутри |
|---|---|
| [`00-methodology`](00-methodology/README.md) | Рамка анализа, гипотезы, источники, ограничения |
| [`01-market-context`](01-market-context/README.md) | Block 1: рынок и метрики (Kaspi 20-F, годовые отчёты Halyk) |
| [`02-ux-audit`](02-ux-audit/README.md) | Block 2: UX-аудит по отзывам в сторах и скриншотам |
| [`03-system-analysis`](03-system-analysis/README.md) | Block 3: системные гипотезы, outside-in reconstruction |
| [`04-value-loss-model`](04-value-loss-model/README.md) | Block 4: сценарная модель потерь с явными допущениями |
| [`data/reviews`](data/reviews/README.md) | Сырые и размеченные отзывы из App Store / Google Play |
| [`diagrams`](diagrams/README.md) | Диаграммы в Mermaid |

## Roadmap

- [x] Skeleton — каркас репозитория
- [ ] Block 1 — Market context
- [ ] Block 2 — UX audit
- [ ] Block 3 — System analysis
- [ ] Block 4 — Value loss model
- [ ] Executive summary

## Disclaimer

Анализ основан исключительно на публичных источниках и личном опыте пользования приложениями. Выводы о внутренних системах являются гипотезами (outside-in reconstruction), а не инсайдерской информацией.

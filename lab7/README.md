# Лабораторна робота №7 — Варіант 1

**Тема:** Використання CSS Flexbox, Grid Layout, transitions та animations для верстки сторінки новин.

**Варіант 1:** `header#events_container`.

## Структура

```
lab7_variant1/
├── index.html      — сторінка з блоком подій і сіткою новин
├── css/styles.css  — стилі, Flexbox, Grid, медіа-запити, анімації
└── README.md
```

## Що зроблено

- `header#events_container` — блок «Незабаром у Львівській політехніці»,
  зверстаний на **Flexbox** (`display: flex`, `flex-wrap: wrap`,
  `flex-basis`, `gap`, `align-items`, `justify-content`).
- `main` → `div.main-container` → блок «Новини університету» —
  сітка з 12 новин на **CSS Grid Layout**
  (`display: grid`, `grid-template-columns`, `gap`).
- Адаптивність — три брейкпоінти:
  - mobile, до 767px — 1 колонка;
  - tablet, 768–1023px — 2 колонки;
  - desktop, 1024px і більше — 4 колонки.
- `transition` — для кольору посилань, прозорості й масштабу зображень,
  підняття картки та тіні.
- `animation` — `fadeInUp` з каскадною затримкою для карток.
- Додано `prefers-reduced-motion` для користувачів, які вимкнули анімації.

## Фото та шрифти

Фотографії взято з офіційного сайту [lpnu.ua](https://lpnu.ua/) і підключено
прямими посиланнями з Інтернету (локальні файли не використовуються).
Шрифти — Google Fonts (Roboto, Roboto Condensed).

## Відповіді на питання вихідного контролю

**4.1. Які властивості CSS Flexbox використано?**

`display: flex`, `flex-direction: column`, `flex-wrap: wrap`,
`flex: 0 0 …` / `flex: 1 1 auto`, `justify-content: flex-start`,
`align-items: stretch`, `gap`, а також `align-self` через
вирівнювання дати (`align-self: flex-start`).

**4.2. Як реалізовано сітку новин на lpnu.ua і чим вона відрізняється?**

На lpnu.ua використовується Drupal Views разом із сіткою Bootstrap:
рядки `.row` і колонки `.col-12 .col-sm-6 .col-md-3`, тобто ширина
задається класами, а елементи вирівнюються через float/clearfix.
У моїй роботі сітка зроблена через `display: grid` і
`grid-template-columns: repeat(4, 1fr)` з `gap`, без додаткових
обгорток `.row`/`.col-*`; кількість колонок змінюється медіа-запитами.

**4.3. Які брейкпоінти додано?**

- до 767px — мобільні пристрої, 1 колонка;
- 768–1023px — планшети, 2 колонки;
- 1024px і більше — настільні ПК, 4 колонки.

**4.4. Які властивості CSS Grid Layout використано?**

`display: grid`, `grid-template-columns: 1fr` та
`repeat(2, 1fr)` / `repeat(4, 1fr)`, `gap`, `align-items: start`.

## Примітка

Операції з git (створення вітки `lab7`, merge, push) не виконувалися,
оскільки за умовою завдання репозиторій і налаштування VSCode не змінюються.
Готовий результат лежить у папці `Default Project/lab7_variant1`.

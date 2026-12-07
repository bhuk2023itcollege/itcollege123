# Лабораторна робота №8 — Варіант 1

**Тема:** Використання SCSS для створення адаптивних стилів.

**Основа:** лабораторна робота №7, варіант 1 — `header#events_container`
(Flexbox-блок подій + CSS Grid-сітка новин).

## Структура

```
lab8/
├── index.html          — сторінка (скопійована з lab7, змінено title)
├── scss/
│   └── styles.scss     — вихідні стилі на SCSS
├── css/
│   ├── styles.css      — скомпільований CSS
│   └── styles.css.map  — source map
└── README.md
```

## Що зроблено

- Вміст `lab7/css/styles.css` перенесено в `lab8/scss/styles.scss`.
- Додано та використано змінні:
  - кольори — `$primary-color`, `$secondary-color`, `$accent-color`,
    `$text-color`, `$muted-color`, `$card-bg`, `$white`, `$border-color`;
  - розміри шрифтів — `$font-size-base`, `$font-size-small`,
    `$font-size-date`, `$font-size-h2`, `$font-size-h2-tablet`,
    `$font-size-h2-mobile`, `$font-size-card-title`, `$font-size-event-title`;
  - шрифти, відступ `$gap` і тінь картки `$card-shadow`.
- Селектори організовано через **вкладеність** відповідно до ієрархії HTML:
  `.view-header → h2 → a`, `.event-card → > a / img / .event_date / h3`,
  `.news-card → a / .news_teaser / h3`.
- Створено мапу брейкпоінтів і міксин `respond-to`:
  ```scss
  $breakpoints: (
    mobile: 576px,
    tablet: 768px,
    desktop: 1024px,
  );

  @mixin respond-to($breakpoint) {
    @if map.has-key($breakpoints, $breakpoint) {
      @media (min-width: map.get($breakpoints, $breakpoint)) {
        @content;
      }
    } @else {
      @error "Невідомий брейкпоінт `#{$breakpoint}`.";
    }
  }
  ```
- Міксин `card-hover` винесено для ефекту підняття картки й тіні.
- Каскадні затримки анімації `fadeInUp` генеруються циклами `@for`
  замість ручного дублювання 14 правил.
- Збережено Flexbox-верстку блоку подій, CSS Grid-сітку новин,
  `transition`, `animation` і `prefers-reduced-motion`.

## Компіляція

З папки `lab8`:

```bash
sass scss/styles.scss css/styles.css
```

або у режимі стеження, як у завданні:

```bash
sass --watch scss:css
```

Dart Sass за замовчуванням створює поруч із `css/styles.css` файл
`css/styles.css.map` і додає в кінець CSS рядок
`/*# sourceMappingURL=styles.css.map */`.

## Перевірка

Перевірено в браузері на локальному сервері:

| Ширина вікна | Колонок у сітці новин | `flex-basis` карток подій |
| ------------ | --------------------- | ------------------------- |
| 375 px       | 1                     | `100%`                    |
| 800 px       | 2                     | `calc(50% - 12px)`        |
| 1280 px      | 4                     | `calc(25% - 18px)`        |

Усі 16 зображень завантажуються, помилок у консолі та мережі немає.

## Відповіді на питання вихідного контролю

**4.1. Що таке SCSS і чим він відрізняється від CSS?**

SCSS (Sassy CSS) — це метамова й синтаксис препроцесора Sass. Вона є
надмножиною CSS: будь-який коректний CSS є коректним SCSS. SCSS додає
можливості, яких немає в чистому CSS: змінні, вкладеність, міксини,
функції, математику, цикли, умови, часткові файли (`@use`/`@import`)
тощо. Браузер не розуміє SCSS напряму, тому його потрібно
скомпілювати у звичайний CSS. Відмінність від CSS: CSS — це мова опису
стилів, яку браузер застосовує безпосередньо, а SCSS — інструмент
розробника для зручнішого й повторно використовуваного коду, який
перетворюється на CSS під час збирання.

**4.2. Як оголошуються змінні в SCSS? Наведіть приклад з роботи.**

Змінна починається зі знака `$`, потім ім'я, двокрапка й значення:

```scss
$primary-color: #2E3192;
$secondary-color: #0076A8;
$text-color: #333333;

$font-size-base: 1.6rem;
$font-size-h2: 2.8rem;
```

У роботі, наприклад, колір основного тексту задано як
`color: $text-color;`, а розмір заголовка — `font-size: $font-size-h2;`.
Під час компіляції Sass підставляє ці значення у CSS.

**4.3. Як використовуються міксини в SCSS? Наведіть приклад з роботи.**

Міксин оголошується через `@mixin`, може приймати параметри й
вставляється через `@include`. Приклад з роботи:

```scss
@mixin respond-to($breakpoint) {
  @if map.has-key($breakpoints, $breakpoint) {
    @media (min-width: map.get($breakpoints, $breakpoint)) {
      @content;
    }
  }
}

.news-grid {
  grid-template-columns: 1fr;

  @include respond-to(tablet) {
    grid-template-columns: repeat(2, 1fr);
  }

  @include respond-to(desktop) {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

Тут `@content` дозволяє передати всередині `@include` будь-які
властивості, а міксин сам формує потрібний `@media`. Також у роботі є
міксин `card-hover` для підняття картки й тіні.

**4.4. Які брейкпоінти екрану додали на сторінці?**

Три брейкпоінти, задані в мапі `$breakpoints`:

- `mobile` — від `576px`;
- `tablet` — від `768px`;
- `desktop` — від `1024px`.

За ними: до 767px — одна колонка, від 768px — дві колонки, від
1024px — чотири колонки. Додатково зберігається медіа-запит
`prefers-reduced-motion` для вимкнення анімацій.

**4.5. Що таке source map і як його створити при компіляції SCSS у CSS?**

Source map — це файл (`.css.map`), який пов'язує правила
скомпільованого CSS з вихідними рядками SCSS. Завдяки йому інструменти
розробника в браузері показують, у якому саме місці `styles.scss`
задано стиль, а не лише номер рядка в `styles.css`. Це значно спрощує
налагодження.

Dart Sass створює source map автоматично під час компіляції у файл:

```bash
sass scss/styles.scss css/styles.css
```

У результаті з'являються `css/styles.css` і `css/styles.css.map`, а в
кінці CSS додається `/*# sourceMappingURL=styles.css.map */`. Якщо
потрібно вимкнути карту, використовують `--no-source-map`.

## Примітка

Операції з git (створення вітки `lab8`, merge, push) не виконувалися,
оскільки за домовленістю репозиторій і налаштування VSCode не
змінюються. Готовий результат лежить у папці `Default Project/lab8`.

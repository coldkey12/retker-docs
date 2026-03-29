# Design System — Subsidy Scoring Platform

> **Стиль:** минималистичный SaaS-дизайн в духе uwwa.co — чистый, типографически сильный, с приглушённой палитрой и аккуратными деталями.
> **Цель документа:** дать разработчику достаточно контекста, чтобы собрать стилистически консистентный UI без Figma-макетов.

---

## 1. Палитра цветов

### Основные цвета

| Роль | Hex | Описание |
|------|-----|----------|
| `--bg-primary` | `#F2F0ED` | Основной фон — тёплый off-white, не чисто белый |
| `--bg-secondary` | `#E8E4DF` | Фон карточек, секций, hover-состояний |
| `--bg-accent` | `#C9B8AD` | Акцентный muted-розовый/бежевый (теги, бейджи, прогресс-бары) |
| `--text-primary` | `#1A1A1A` | Основной текст — почти чёрный |
| `--text-secondary` | `#6B6560` | Вторичный текст, подписи, метки |
| `--text-muted` | `#9C9590` | Плейсхолдеры, неактивные элементы |
| `--border` | `#D9D5D0` | Границы, разделители |
| `--surface-dark` | `#2A2A2A` | Кнопки CTA, навбар-элементы, тёмные блоки |
| `--surface-black` | `#1A1A1A` | Заливка акцентных кнопок |

### Статусные цвета (для скоринга)

| Роль | Hex | Описание |
|------|-----|----------|
| `--status-high` | `#2D6A4F` | Высокий скор / одобрено — приглушённый зелёный |
| `--status-medium` | `#B08D57` | Средний скор / на рассмотрении — тёплый янтарный |
| `--status-low` | `#A44A3F` | Низкий скор / отклонено — приглушённый красный |
| `--status-high-bg` | `#E8F0EC` | Фон для high-status бейджей |
| `--status-medium-bg` | `#F5F0E6` | Фон для medium-status бейджей |
| `--status-low-bg` | `#F5EAEA` | Фон для low-status бейджей |

### Правила

- **Никогда не использовать чисто белый `#FFFFFF`** как основной фон — только тёплые оттенки.
- **Никогда не использовать яркие/насыщенные цвета** для статусов — всё приглушённое, muted.
- Контраст текста на фоне должен быть ≥ 4.5:1 (WCAG AA).

---

## 2. Типографика

### Шрифты

| Роль | Шрифт | Fallback |
|------|-------|----------|
| Заголовки | **Inter** (weight 600–700) | `system-ui, -apple-system, sans-serif` |
| Текст | **Inter** (weight 400–500) | `system-ui, -apple-system, sans-serif` |
| Моноширинный (данные, числа) | **JetBrains Mono** или **SF Mono** | `monospace` |

> Если Inter недоступен, допустимая замена: **DM Sans**, **Manrope**.

### Размеры

| Элемент | Размер | Weight | Letter-spacing | Line-height |
|---------|--------|--------|----------------|-------------|
| Hero / H1 | `56–72px` | 700 | `-0.03em` (сжатый) | `1.05` |
| H2 (секция) | `36–44px` | 600 | `-0.02em` | `1.15` |
| H3 (карточка) | `24–28px` | 600 | `-0.01em` | `1.25` |
| H4 (подзаголовок) | `18–20px` | 600 | `0` | `1.3` |
| Body | `15–16px` | 400 | `0` | `1.6` |
| Small / caption | `12–13px` | 500 | `0.04em` (разрежённый) | `1.4` |
| Label / uppercase | `11–13px` | 600 | `0.08–0.12em` | `1.4` |

### Правила типографики

- Заголовки — **tight letter-spacing** (сжатый трекинг), это даёт премиальный вид.
- Uppercase текст — **только** для мелких лейблов, тегов и навигации. Крупный uppercase запрещён.
- Максимальная ширина текстового блока: **640px** (`max-width: 40rem`).
- Для числовых данных и скоров использовать **tabular-nums** (`font-variant-numeric: tabular-nums`).

---

## 3. Сетка и отступы

### Spacing Scale (8px система)

```
4px  — xs     (внутренние padding мелких элементов)
8px  — sm     (gap между inline-элементами)
12px — md     (padding кнопок, отступы в карточках)
16px — base   (стандартный gap)
24px — lg     (отступы между элементами внутри секции)
32px — xl     (отступы между группами)
48px — 2xl    (отступы между секциями)
64px — 3xl    (отступы между крупными секциями)
96px — 4xl    (top/bottom padding для hero-секций)
```

### Layout

- **Максимальная ширина контента:** `1200px` с `padding: 0 24px` по бокам.
- **Сетка:** CSS Grid или Flexbox, 12-колоночная система.
- **Карточки и таблицы:** растягиваются на всю ширину контейнера.

---

## 4. Скругления (Border Radius)

| Элемент | Radius |
|---------|--------|
| Кнопки | `100px` (pill-shaped, полностью скруглённые) |
| Карточки | `12–16px` |
| Инпуты | `8–10px` |
| Бейджи / теги | `100px` (pill) |
| Аватарки | `50%` (круг) |
| Модалки | `16–20px` |
| Тултипы | `8px` |

### Правило

Кнопки и бейджи — **всегда pill-shape**. Карточки и контейнеры — **мягкое скругление**. Никаких sharp corners (0px radius) кроме разделительных линий.

---

## 5. Кнопки

### Primary (CTA)

```css
.btn-primary {
  background: var(--surface-black);    /* #1A1A1A */
  color: #FFFFFF;
  padding: 12px 28px;
  border-radius: 100px;               /* pill */
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.01em;
  border: none;
  cursor: pointer;
  transition: opacity 0.2s ease;
}
.btn-primary:hover {
  opacity: 0.85;
}
```

### Secondary (outline)

```css
.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  padding: 12px 28px;
  border-radius: 100px;
  font-size: 14px;
  font-weight: 500;
  border: 1.5px solid var(--border);
  cursor: pointer;
  transition: background 0.2s ease, border-color 0.2s ease;
}
.btn-secondary:hover {
  background: var(--bg-secondary);
  border-color: var(--text-secondary);
}
```

### Ghost (text-only)

```css
.btn-ghost {
  background: none;
  color: var(--text-primary);
  padding: 8px 4px;
  font-size: 14px;
  font-weight: 500;
  border: none;
  cursor: pointer;
  /* стрелка → рядом с текстом */
}
```

### Правила кнопок

- CTA-кнопка на странице — **одна или две**, не больше.
- Иконки в кнопках: стрелка `→` или `←`, минимально.
- Никаких gradient-кнопок, теней на кнопках, или 3D-эффектов.

---

## 6. Карточки

```css
.card {
  background: var(--bg-primary);       /* или чуть светлее */
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 24px;
  transition: border-color 0.2s ease;
}
.card:hover {
  border-color: var(--text-muted);
}
```

### Правила карточек

- **Без теней** (no box-shadow). Разделение — через border и фон.
- Внутри карточки: заголовок (H4), вторичный текст, опционально бейдж или числовое значение.
- Если карточка кликабельна — показывать `→` в углу при hover.

---

## 7. Таблицы и списки

### Стиль таблиц

```css
.table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
}
.table th {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-secondary);
  padding: 12px 16px;
  border-bottom: 1.5px solid var(--border);
  text-align: left;
}
.table td {
  font-size: 15px;
  font-weight: 400;
  color: var(--text-primary);
  padding: 16px;
  border-bottom: 1px solid var(--border);
}
.table tr:hover td {
  background: var(--bg-secondary);
}
```

### Нумерованные списки (как на uwwa)

- Формат: `01`, `02`, `03` — с ведущим нулём.
- Номер — крупный, `text-secondary`.
- Справа от номера — `(+)` или иконка раскрытия.
- Название элемента — справа, uppercase, `font-weight: 600`.
- Разделитель — тонкая горизонтальная линия `1px solid var(--border)`.

---

## 8. Навбар

```
[Logo]                    [nav links]              [Book a call]  [CTA Button]
```

- Высота: `64–72px`.
- Фон: `var(--bg-primary)`, без тени.
- Лого: текстовый логотип, lowercase, `font-weight: 700`, `18–20px`.
- Ссылки: `font-size: 14px`, `font-weight: 500`, стандартный цвет текста.
- CTA: pill-кнопка `--surface-black` с белым текстом.
- При скролле: можно добавить `backdrop-filter: blur(12px)` и лёгкую прозрачность фона.

---

## 9. Бегущая строка (Marquee / Ticker)

Горизонтальная полоса с ключевыми словами, разделёнными декоративными символами:

```
✳ ANALYTICS  ——→  HEALTHCARE  ✳  EFFICIENCY  ——→  INNOVATION  ✳
```

- Текст: uppercase, `12–13px`, `letter-spacing: 0.1em`, `color: var(--text-secondary)`.
- Разделители: стрелки `——→`, `←——→`, звёздочки `✳`, плюсы `+`.
- Анимация: `translateX` бесконечный цикл, скорость `30–40s`.
- Фон: `var(--bg-primary)`, тонкие `border-top` и `border-bottom`.

---

## 10. Секции и композиция

### Hero-секция

- Огромный заголовок (56–72px) слева, описание справа (мелкий текст, `max-width: 300px`).
- Декоративные элементы между словами: стрелки `↗→`, символы `✳`, абстрактные SVG.
- CTA-ссылка внизу описания: `→ Explore works` стиль.

### Секция "How it works" / Services

- Подзаголовок: `/HOW IT WORKS/` — слеши вокруг, uppercase, мелкий.
- Заголовок секции: H2, стандартный.
- Прогресс-бар: тонкая полоса, чёрная заливка на `--bg-secondary`, с `✳` маркером.
- Шаги: `/01/  STEP /02/  /03/` — с номерами, активный выделен bold.

### Секция списка (Services)

- Нумерация: `01` — `08`.
- Каждая строка: номер | `(+)` | название (uppercase, справа).
- Разделитель: `1px solid var(--border)`.
- При hover: фон строки меняется на `var(--bg-secondary)`.

---

## 11. Иконки и декор

### Подход

- **Иконки:** Lucide React или простые SVG-иконки, `stroke-width: 1.5–2`, `24px`.
- **Декоративные символы:** `✳`, `→`, `↗`, `+`, `←→` — используются как визуальные разделители и акценты.
- **Абстрактные иллюстрации:** line-art стиль, одноцветные (`--surface-dark`), без заливки или с `--bg-accent` заливкой. Геометрические формы, механизмы.

### Правила

- Никаких emoji в интерфейсе.
- Никаких цветных иконок — только монохром.
- Декоративные элементы — тонкие, аккуратные, не перегруженные.

---

## 12. Анимации и переходы

| Что | Свойство | Длительность | Easing |
|-----|----------|-------------|--------|
| Hover на кнопках | `opacity`, `background` | `200ms` | `ease` |
| Hover на карточках | `border-color` | `200ms` | `ease` |
| Hover на строках таблицы | `background` | `150ms` | `ease` |
| Появление секций (scroll) | `opacity`, `translateY` | `500–600ms` | `ease-out` |
| Бегущая строка | `translateX` | `30–40s` | `linear` |

### Правила

- Анимации **тонкие и незаметные**. Никаких bounce, spring, или agressive motion.
- `translateY` при появлении: `20–30px` максимум.
- Не анимировать всё подряд — только ключевые элементы.

---

## 13. Адаптивность

| Breakpoint | Ширина | Поведение |
|------------|--------|-----------|
| Desktop | `≥1024px` | Полная сетка, боковые панели |
| Tablet | `768–1023px` | Свёрнутая навигация, стек карточек |
| Mobile | `<768px` | Одна колонка, бургер-меню, уменьшенные заголовки |

### Масштабирование типографики

- H1: `72px` → `40px` на мобильном.
- H2: `40px` → `28px`.
- Body: остаётся `15–16px`.

---

## 14. Что НЕ делать

- ❌ Яркие/насыщенные цвета (синий, красный, зелёный в полную силу)
- ❌ Тени на карточках (`box-shadow`)
- ❌ Градиенты на фонах или кнопках
- ❌ Rounded corners = 0 (всё должно быть скруглено)
- ❌ Чисто белый фон `#FFFFFF`
- ❌ Более 2 шрифтов
- ❌ Emoji в интерфейсе
- ❌ Иконки с заливкой (filled icons)
- ❌ Жирные borders (>2px)
- ❌ Анимации длиннее 600ms

---

## 15. Быстрый чеклист

Перед коммитом UI-компонента проверь:

- [ ] Фон `#F2F0ED`, не `#FFFFFF`
- [ ] Кнопки pill-shaped (`border-radius: 100px`)
- [ ] Заголовки с tight letter-spacing (`-0.02em`)
- [ ] Uppercase только на мелких лейблах
- [ ] Карточки без теней, с `1px border`
- [ ] Числа в `tabular-nums`
- [ ] Цвета статусов приглушённые (muted green/amber/red)
- [ ] Hover-эффекты тонкие, `200ms ease`
- [ ] Текстовые блоки не шире `640px`
- [ ] Spacing кратен `8px`
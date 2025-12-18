# 🎨 Полный гайд по HTML и CSS

## 📖 СОДЕРЖАНИЕ
1. [История и философия](#история-и-философия)
2. [Основы HTML](#основы-html)
3. [Структура документа](#структура-документа)
4. [Основы CSS](#основы-css)
5. [CSS Box Model и позиционирование](#css-box-model-и-позиционирование)
6. [Flexbox и Grid](#flexbox-и-grid)
7. [Отзывчивый дизайн](#отзывчивый-дизайн)
8. [Анимации и трансформации](#анимации-и-трансформации)
9. [CSS Методологии](#css-методологии)
10. [Современные возможности](#современные-возможности)

---

## 🕰️ ИСТОРИЯ И ФИЛОСОФИЯ

### 📅 Хронология развития
**HTML (1991)**:
- Создан Тимом Бернерсом-Ли для обмена научными документами
- HTML 1.0 (1993) - 18 элементов
- HTML 2.0 (1995) - первая стандартизация IETF
- HTML 4.0 (1997) - разделение структуры и стилей
- XHTML (2000) - XML-версия HTML
- **HTML5 (2014)** - современный стандарт

**CSS (1996)**:
- Создан Хоком Виум Ли для разделения контента и оформления
- CSS1 (1996) - базовые свойства
- CSS2 (1998) - позиционирование, медиа-типы
- CSS2.1 (2004) - исправление ошибок
- CSS3 (1999-по н.в.) - модульная система

### 🧠 Философские принципы
**HTML**:
- Семантика превыше всего (каждый элемент имеет значение)
- Прогрессивное улучшение (работает везде, улучшается где можно)
- Доступность по умолчанию
- Разделение ответственности (HTML = структура)

**CSS**:
- Каскадность (Cascade) - правила наследуются и переопределяются
- Наследование (Inheritance) - свойства передаются потомкам
- Специфичность (Specificity) - какие правила приоритетнее
- Адаптивность - один код для всех устройств

---

## 🔰 ОСНОВЫ HTML

### 🏗️ Структура элемента
```html
<тег атрибут="значение" атрибут2>Содержимое</тег>
<!-- 
  < - открытие тега
  тег - имя элемента
  атрибут - дополнительная информация
  > - закрытие открывающего тега
  Содержимое - текст или другие элементы
  </тег> - закрывающий тег
-->
```

### 📋 Основные теги
```html
<!-- Заголовки (иерархия важна для SEO) -->
<h1>Главный заголовок</h1> <!-- Только один на странице -->
<h2>Подзаголовок</h2>
<h3>Раздел статьи</h3>
<h4>Подраздел</h4>
<h5>Мелкий заголовок</h5>
<h6>Самый мелкий</h6>

<!-- Параграфы -->
<p>Это абзац текста. Он создает блоковый элемент.</p>

<!-- Ссылки -->
<a href="https://example.com" target="_blank">Текст ссылки</a>

<!-- Изображения -->
<img src="путь/к/изображению.jpg" alt="Описание изображения">

<!-- Списки -->
<ul>  <!-- Маркированный список -->
  <li>Пункт 1</li>
  <li>Пункт 2</li>
</ul>

<ol>  <!-- Нумерованный список -->
  <li>Первый пункт</li>
  <li>Второй пункт</li>
</ol>

<!-- Формы -->
<form action="/submit" method="POST">
  <input type="text" name="username" placeholder="Имя">
  <input type="password" name="password">
  <input type="email" name="email">
  <button type="submit">Отправить</button>
</form>
```

### 🏷️ Семантические теги HTML5
```html
<!-- Разметка страницы -->
<header>Шапка сайта (лого, навигация)</header>
<nav>Навигационное меню</nav>
<main>Основное содержимое</main>
<article>Самостоятельная статья</article>
<section>Логический раздел</section>
<aside>Боковая панель</aside>
<footer>Подвал сайта</footer>

<!-- Семантические элементы -->
<figure>  <!-- Иллюстрации с подписью -->
  <img src="image.jpg" alt="Описание">
  <figcaption>Подпись к изображению</figcaption>
</figure>

<time datetime="2024-01-15">15 января 2024</time>
<mark>Выделенный текст</mark>
<progress value="75" max="100">75%</progress>
<details>  <!-- Раскрывающийся блок -->
  <summary>Заголовок</summary>
  <p>Содержимое</p>
</details>
```

### 📝 Формы и ввод данных
```html
<form id="myForm">
  <!-- Текстовые поля -->
  <input type="text" name="name" required>
  <input type="password" name="pass">
  <input type="email" name="email">
  <input type="tel" name="phone" pattern="[0-9]{10}">
  <input type="url" name="website">
  
  <!-- Числа и диапазоны -->
  <input type="number" name="age" min="18" max="99" step="1">
  <input type="range" name="volume" min="0" max="100" step="10">
  
  <!-- Дата и время -->
  <input type="date" name="birthdate">
  <input type="time" name="time">
  <input type="datetime-local" name="datetime">
  
  <!-- Выбор цвета -->
  <input type="color" name="favcolor">
  
  <!-- Файлы -->
  <input type="file" name="document" accept=".pdf,.doc">
  
  <!-- Скрытое поле -->
  <input type="hidden" name="token" value="abc123">
  
  <!-- Чекбоксы и радиокнопки -->
  <label>
    <input type="checkbox" name="subscribe" checked>
    Подписаться на рассылку
  </label>
  
  <label>
    <input type="radio" name="gender" value="male">
    Мужской
  </label>
  
  <!-- Выпадающий список -->
  <select name="country">
    <option value="">Выберите страну</option>
    <option value="ru">Россия</option>
    <option value="us">США</option>
  </select>
  
  <!-- Множественный выбор -->
  <select name="skills" multiple>
    <option value="html">HTML</option>
    <option value="css">CSS</option>
  </select>
  
  <!-- Текстовая область -->
  <textarea name="message" rows="4" cols="50"></textarea>
  
  <!-- Кнопки -->
  <button type="submit">Отправить</button>
  <button type="reset">Сбросить</button>
  <button type="button">Просто кнопка</button>
</form>
```

### ♿ Доступность (Accessibility)
```html
<!-- Атрибуты ARIA -->
<div role="navigation" aria-label="Основное меню">
  <!-- Навигация -->
</div>

<button aria-expanded="false" aria-controls="content">
  Показать больше
</button>

<!-- Атрибуты доступности -->
<img src="cat.jpg" alt="Рыжий кот играет с клубком">
<input type="text" aria-label="Поиск по сайту">
<input type="text" aria-describedby="help-text">
<p id="help-text">Введите ключевые слова</p>

<!-- Лэндинги -->
<div role="main" aria-labelledby="main-title">
  <h1 id="main-title">Заголовок статьи</h1>
</div>

<!-- Живые регионы -->
<div aria-live="polite" aria-atomic="true">
  Новых сообщений: 3
</div>
```

---

## 🏗️ СТРУКТУРА ДОКУМЕНТА

### 📄 Базовая структура HTML5
```html
<!DOCTYPE html>
<html lang="ru" dir="ltr">
<head>
    <!-- Мета-информация -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- Информация для браузеров и поисковиков -->
    <title>Название страницы (до 60 символов)</title>
    <meta name="description" content="Описание страницы (до 160 символов)">
    <meta name="keywords" content="ключевые, слова, через запятую">
    <meta name="author" content="Автор">
    
    <!-- Open Graph (для соцсетей) -->
    <meta property="og:title" content="Заголовок для соцсетей">
    <meta property="og:description" content="Описание для соцсетей">
    <meta property="og:image" content="url/изображения.jpg">
    <meta property="og:type" content="website">
    
    <!-- Favicon -->
    <link rel="icon" href="/favicon.ico" type="image/x-icon">
    <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
    
    <!-- Подключение CSS -->
    <link rel="stylesheet" href="styles.css">
    
    <!-- Предзагрузка ресурсов -->
    <link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    
    <!-- Канонический URL -->
    <link rel="canonical" href="https://example.com/page">
</head>
<body>
    <!-- Содержимое страницы -->
    
    <!-- Подключение JavaScript -->
    <script src="script.js" defer></script>
</body>
</html>
```

### 🧩 Типичная структура страницы
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой сайт</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Шапка сайта -->
    <header class="header">
        <div class="container">
            <a href="/" class="logo">
                <img src="logo.svg" alt="Логотип компании">
            </a>
            
            <!-- Основная навигация -->
            <nav class="nav" aria-label="Основное меню">
                <ul class="nav-list">
                    <li><a href="#home" class="nav-link">Главная</a></li>
                    <li><a href="#about" class="nav-link">О нас</a></li>
                    <li><a href="#services" class="nav-link">Услуги</a></li>
                    <li><a href="#contact" class="nav-link">Контакты</a></li>
                </ul>
            </nav>
            
            <button class="menu-toggle" aria-label="Открыть меню">☰</button>
        </div>
    </header>
    
    <!-- Основное содержимое -->
    <main class="main">
        <!-- Герой-секция -->
        <section class="hero">
            <div class="container">
                <h1 class="hero-title">Заголовок страницы</h1>
                <p class="hero-subtitle">Подзаголовок с описанием</p>
                <a href="#cta" class="button">Призыв к действию</a>
            </div>
        </section>
        
        <!-- Секция о нас -->
        <section class="about" id="about">
            <div class="container">
                <h2>О нас</h2>
                <article class="about-content">
                    <p>Текст о компании...</p>
                </article>
            </div>
        </section>
        
        <!-- Карточки услуг -->
        <section class="services" id="services">
            <div class="container">
                <h2>Наши услуги</h2>
                <div class="services-grid">
                    <article class="service-card">
                        <h3>Услуга 1</h3>
                        <p>Описание услуги</p>
                    </article>
                    <!-- Еще карточки... -->
                </div>
            </div>
        </section>
    </main>
    
    <!-- Боковая панель (если нужно) -->
    <aside class="sidebar">
        <section class="widget">
            <h3>Последние новости</h3>
            <!-- Содержимое виджета -->
        </section>
    </aside>
    
    <!-- Подвал -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 Мой сайт. Все права защищены.</p>
            
            <!-- Дополнительная навигация -->
            <nav class="footer-nav" aria-label="Дополнительное меню">
                <ul>
                    <li><a href="/privacy">Политика конфиденциальности</a></li>
                    <li><a href="/terms">Условия использования</a></li>
                </ul>
            </nav>
        </div>
    </footer>
</body>
</html>
```

### 📱 Адаптивная мета-информация
```html
<head>
    <!-- Базовые мета-теги -->
    <meta charset="UTF-8">
    
    <!-- Viewport для адаптивности -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
    
    <!-- Цвет темы браузера -->
    <meta name="theme-color" content="#4285f4">
    
    <!-- Мобильная специфика -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    
    <!-- Предотвращение номера телефона как ссылки -->
    <meta name="format-detection" content="telephone=no">
    
    <!-- Индексация -->
    <meta name="robots" content="index, follow">
    <meta name="googlebot" content="index, follow">
</head>
```

---

## 🎨 ОСНОВЫ CSS

### 🎯 Синтаксис и селекторы
```css
/* Базовый синтаксис */
селектор {
    свойство: значение;
    другое-свойство: значение1 значение2;
}

/* Типы селекторов */

/* По тегу */
div { color: red; }

/* По классу */
.class-name { color: blue; }

/* По ID */
#element-id { color: green; }

/* Универсальный селектор */
* { margin: 0; }

/* По атрибуту */
[type="text"] { border: 1px solid #ccc; }
[href^="https"] { /* Начинается с https */ }
[href$=".pdf"] { /* Заканчивается на .pdf */ }
[class*="button"] { /* Содержит "button" */ }

/* Комбинаторы */

/* Потомки */
div p { color: gray; } /* Все p внутри div */

/* Дочерние элементы */
div > p { color: black; } /* Только непосредственные дочерние p */

/* Соседний элемент */
h1 + p { margin-top: 0; } /* Первый p после h1 */

/* Общие соседи */
h1 ~ p { color: blue; } /* Все p после h1 */

/* Псевдоклассы */
a:hover { color: red; }
input:focus { outline: 2px solid blue; }
li:first-child { font-weight: bold; }
li:last-child { border-bottom: none; }
li:nth-child(3) { background: yellow; }
li:nth-child(odd) { background: #f0f0f0; }
tr:nth-child(even) { background: #f9f9f9; }

/* Псевдоэлементы */
p::first-line { font-weight: bold; }
p::first-letter { font-size: 2em; }
li::before { content: "• "; }
li::after { content: ""; display: block; }
```

### 🎨 Цвета и типографика
```css
/* Цвета */
.цвета {
    color: red;                    /* Имя цвета */
    color: #ff0000;                /* HEX */
    color: #f00;                   /* Короткий HEX */
    color: rgb(255, 0, 0);         /* RGB */
    color: rgba(255, 0, 0, 0.5);   /* RGB с альфа-каналом */
    color: hsl(0, 100%, 50%);      /* HSL */
    color: hsla(0, 100%, 50%, 0.5);/* HSL с альфа-каналом */
    color: oklch(0.7 0.2 0.1);     /* OKLCH (современный) */
}

/* Типографика */
.типографика {
    /* Семейство шрифтов */
    font-family: "Helvetica Neue", Arial, sans-serif;
    
    /* Размер */
    font-size: 16px;       /* Абсолютный */
    font-size: 1rem;       /* Относительный (от корня) */
    font-size: 1em;        /* Относительный (от родителя) */
    font-size: 100%;       /* Проценты */
    
    /* Начертание */
    font-weight: 400;      /* normal */
    font-weight: 700;      /* bold */
    font-weight: lighter;  /* светлее родителя */
    font-weight: bolder;   /* жирнее родителя */
    
    /* Стиль */
    font-style: normal;    /* обычный */
    font-style: italic;    /* курсив */
    font-style: oblique;   /* наклонный */
    
    /* Высота строки */
    line-height: 1.5;      /* без единиц измерения (умножается на font-size) */
    line-height: 24px;     /* фиксированная высота */
    
    /* Интервалы */
    letter-spacing: 0.1em; /* межбуквенный интервал */
    word-spacing: 0.2em;   /* межсловный интервал */
    
    /* Выравнивание */
    text-align: left;      /* по левому краю */
    text-align: center;    /* по центру */
    text-align: right;     /* по правому краю */
    text-align: justify;   /* по ширине */
    
    /* Трансформация */
    text-transform: uppercase;    /* ВСЕ ЗАГЛАВНЫЕ */
    text-transform: lowercase;    /* все строчные */
    text-transform: capitalize;   /* Каждое Слово С Заглавной */
    text-transform: none;         /* как в HTML */
    
    /* Декорация */
    text-decoration: none;         /* без декорации */
    text-decoration: underline;    /* подчеркивание */
    text-decoration: line-through; /* зачеркивание */
    text-decoration: overline;     /* надчеркивание */
    
    /* Обрезка текста */
    overflow: hidden;
    text-overflow: ellipsis;   /* ... */
    white-space: nowrap;       /* запрет переноса */
    
    /* Тень текста */
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
    
    /* Направление текста */
    direction: ltr;            /* слева направо */
    direction: rtl;            /* справа налево */
}
```

### 🖼️ Фоны и градиенты
```css
.фоны {
    /* Цвет фона */
    background-color: #ffffff;
    
    /* Изображение */
    background-image: url('image.jpg');
    
    /* Повторение */
    background-repeat: repeat;      /* повторять */
    background-repeat: no-repeat;   /* не повторять */
    background-repeat: repeat-x;    /* по горизонтали */
    background-repeat: repeat-y;    /* по вертикали */
    background-repeat: space;       /* равномерно с пробелами */
    background-repeat: round;       /* масштабировать чтобы заполнить */
    
    /* Позиция */
    background-position: center;    /* центрировать */
    background-position: left top;  /* левый верхний угол */
    background-position: 50% 50%;   /* координаты в процентах */
    background-position: 20px 10px; /* координаты в пикселях */
    
    /* Прикрепление */
    background-attachment: scroll;  /* скроллится с контентом */
    background-attachment: fixed;   /* фиксированный фон */
    background-attachment: local;   /* скроллится с элементом */
    
    /* Размер */
    background-size: cover;         /* заполнить весь элемент */
    background-size: contain;       /* целиком поместить в элемент */
    background-size: 100px 200px;   /* конкретный размер */
    background-size: 50% auto;      /* процент от элемента */
    
    /* Градиенты */
    background-image: linear-gradient(to right, red, blue);
    background-image: linear-gradient(45deg, red, yellow, blue);
    background-image: radial-gradient(circle, red, yellow);
    background-image: conic-gradient(red, yellow, green);
    
    /* Множественные фоны */
    background-image: 
        url('pattern.png'),
        linear-gradient(to bottom, transparent, black);
    background-blend-mode: multiply; /* смешивание фонов */
}
```

---

## 📦 CSS BOX MODEL И ПОЗИЦИОНИРОВАНИЕ

### 📐 Box Model
```css
.коробка {
    /* Content box */
    width: 300px;           /* Ширина содержимого */
    height: 200px;          /* Высота содержимого */
    
    /* Padding - внутренний отступ */
    padding: 20px;          /* Все стороны */
    padding: 10px 20px;     /* Верх/низ | Лево/право */
    padding: 10px 20px 30px 40px; /* По часовой: верх, право, низ, лево */
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 30px;
    padding-left: 40px;
    
    /* Border - рамка */
    border: 2px solid #000; /* Все стороны */
    border-width: 2px;
    border-style: solid;    /* solid, dotted, dashed, double, groove, ridge */
    border-color: #000;
    border-radius: 10px;    /* Скругление углов */
    border-radius: 50%;     /* Круг */
    border-top-left-radius: 10px; /* Отдельные углы */
    
    /* Margin - внешний отступ */
    margin: 20px;           /* Все стороны */
    margin: 10px auto;      /* Центрирование блочного элемента */
    margin: 10px 20px 30px 40px; /* По часовой стрелке */
    margin-top: 10px;
    margin-bottom: 20px;
    
    /* Box-sizing */
    box-sizing: content-box; /* Стандарт: width = только content */
    box-sizing: border-box;  /* width = content + padding + border */
}
```

### 🧭 Позиционирование
```css
.позиционирование {
    position: static;      /* По умолчанию, в потоке документа */
    position: relative;    /* Относительно своей позиции */
    position: absolute;    /* Абсолютно относительно ближайшего позиционированного предка */
    position: fixed;       /* Фиксированно относительно viewport */
    position: sticky;      /* Липкое (гибрид relative + fixed) */
    
    /* Смещения (работают для relative, absolute, fixed, sticky) */
    top: 10px;
    right: 20px;
    bottom: 30px;
    left: 40px;
    
    /* Z-index для управления слоями */
    z-index: 10;          /* Больше = выше */
    
    /* Overflow */
    overflow: visible;    /* Контент выходит за границы */
    overflow: hidden;     /* Обрезается */
    overflow: scroll;     /* Всегда полосы прокрутки */
    overflow: auto;       /* Полосы только если нужно */
    overflow-x: hidden;   /* Только по горизонтали */
    overflow-y: auto;     /* Только по вертикали */
    
    /* Обрезка (clip-path) */
    clip-path: circle(50% at 50% 50%);
    clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%);
    clip-path: inset(10% 20% 30% 40%); /* Вырезать прямоугольник */
}
```

### 🎭 Примеры позиционирования
```css
/* Центрирование по горизонтали */
.центрированный-блок {
    width: 300px;
    margin: 0 auto; /* Только для block элементов */
}

/* Абсолютное центрирование */
.абсолютный-центр {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

/* Липкая шапка */
.липкая-шапка {
    position: sticky;
    top: 0;
    z-index: 1000;
}

/* Наложение изображений */
.карточка-с-оверлеем {
    position: relative;
}

.карточка-с-оверлеем img {
    width: 100%;
    display: block;
}

.карточка-с-оверлеем .текст-поверх {
    position: absolute;
    bottom: 20px;
    left: 20px;
    right: 20px;
    background: rgba(0, 0, 0, 0.7);
    color: white;
    padding: 10px;
}

/* Модальное окно */
.модалка {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.модалка-контент {
    background: white;
    padding: 30px;
    max-width: 500px;
    width: 90%;
}
```

---

## 🧩 FLEXBOX И GRID

### 🔄 Flexbox (Одномерные макеты)
```css
.flex-container {
    display: flex;           /* Активация flexbox */
    display: inline-flex;    /* Flex контейнер inline */
    
    /* Направление главной оси */
    flex-direction: row;            /* Слева направо (по умолчанию) */
    flex-direction: row-reverse;    /* Справа налево */
    flex-direction: column;         /* Сверху вниз */
    flex-direction: column-reverse; /* Снизу вверх */
    
    /* Перенос элементов */
    flex-wrap: nowrap;       /* Все в одну строку (по умолчанию) */
    flex-wrap: wrap;         /* Перенос на новую строку */
    flex-wrap: wrap-reverse; /* Перенос в обратном порядке */
    
    /* Краткая запись */
    flex-flow: row wrap;     /* flex-direction + flex-wrap */
    
    /* Выравнивание по главной оси */
    justify-content: flex-start;    /* Начало оси (по умолчанию) */
    justify-content: flex-end;      /* Конец оси */
    justify-content: center;        /* По центру */
    justify-content: space-between; /* Равномерно, без отступов по краям */
    justify-content: space-around;  /* Равномерно, с отступами по краям */
    justify-content: space-evenly;  /* Совершенно равномерно */
    
    /* Выравнивание по поперечной оси */
    align-items: stretch;     /* Растянуть (по умолчанию) */
    align-items: flex-start;  /* Начало оси */
    align-items: flex-end;    /* Конец оси */
    align-items: center;      /* По центру */
    align-items: baseline;    /* По базовой линии текста */
    
    /* Многострочное выравнивание */
    align-content: stretch;    /* Растянуть строки (по умолчанию) */
    align-content: flex-start; /* Начало контейнера */
    align-content: flex-end;   /* Конец контейнера */
    align-content: center;     /* По центру */
    align-content: space-between; /* Как justify-content */
    align-content: space-around;
}

/* Свойства flex-элементов */
.flex-item {
    /* Способность элемента сжиматься */
    flex-shrink: 1;        /* Может сжиматься (по умолчанию) */
    flex-shrink: 0;        /* Не сжимается */
    
    /* Способность элемента растягиваться */
    flex-grow: 0;          /* Не растягивается (по умолчанию) */
    flex-grow: 1;          /* Растягивается пропорционально */
    
    /* Базовый размер элемента */
    flex-basis: auto;      /* Авто размер (по умолчанию) */
    flex-basis: 200px;     /* Фиксированная ширина */
    flex-basis: 50%;       /* Проценты */
    
    /* Краткая запись */
    flex: 1;               /* flex-grow: 1, flex-shrink: 1, flex-basis: 0 */
    flex: 0 0 200px;       /* Не растягивается, не сжимается, ширина 200px */
    flex: auto;            /* flex: 1 1 auto */
    
    /* Порядок элементов */
    order: 0;              /* По умолчанию */
    order: 1;              /* Будет после элементов с order: 0 */
    order: -1;             /* Будет перед элементами с order: 0 */
    
    /* Индивидуальное выравнивание */
    align-self: auto;      /* Как у контейнера (по умолчанию) */
    align-self: flex-start;
    align-self: center;
    align-self: flex-end;
}
```

### 🏗️ Grid (Двумерные макеты)
```css
.grid-container {
    display: grid;           /* Активация grid */
    display: inline-grid;    /* Grid контейнер inline */
    
    /* Определение колонок */
    grid-template-columns: 200px 200px 200px;  /* Три колонки по 200px */
    grid-template-columns: 1fr 2fr 1fr;        /* Доли пространства */
    grid-template-columns: repeat(3, 1fr);     /* Три равные колонки */
    grid-template-columns: minmax(200px, 1fr) 1fr; /* Минимум 200px */
    grid-template-columns: [col1] 1fr [col2] 1fr [col3] 1fr [col-end];
    
    /* Определение строк */
    grid-template-rows: 100px 200px;           /* Две строки */
    grid-template-rows: auto;                  /* Авто высота */
    grid-template-rows: repeat(3, minmax(100px, auto));
    
    /* Области (named areas) */
    grid-template-areas: 
        "header header header"
        "sidebar content content"
        "footer footer footer";
    
    /* Промежутки */
    gap: 20px;              /* И column-gap и row-gap */
    column-gap: 10px;       /* Промежутки между колонками */
    row-gap: 15px;          /* Промежутки между строками */
    
    /* Выравнивание по горизонтали */
    justify-items: stretch;     /* Растянуть (по умолчанию) */
    justify-items: start;       /* Начало ячейки */
    justify-items: center;      /* Центр ячейки */
    justify-items: end;         /* Конец ячейки */
    
    /* Выравнивание по вертикали */
    align-items: stretch;       /* Растянуть (по умолчанию) */
    align-items: start;         /* Начало ячейки */
    align-items: center;        /* Центр ячейки */
    align-items: end;           /* Конец ячейки */
    
    /* Краткая запись выравнивания */
    place-items: center;        /* align-items + justify-items */
    
    /* Выравнивание грида в контейнере */
    justify-content: start;     /* По горизонтали */
    align-content: center;      /* По вертикали */
    place-content: center;      /* Оба сразу */
    
    /* Автоматическое размещение */
    grid-auto-flow: row;        /* По строкам (по умолчанию) */
    grid-auto-flow: column;     /* По колонкам */
    grid-auto-flow: dense;      /* Заполнять пустоты */
    
    /* Автоматические колонки/строки */
    grid-auto-columns: 100px;   /* Для новых колонок */
    grid-auto-rows: minmax(100px, auto); /* Для новых строк */
}

/* Свойства grid-элементов */
.grid-item {
    /* Позиционирование по линиям */
    grid-column-start: 1;
    grid-column-end: 3;         /* Занять с 1 по 3 линию */
    grid-row-start: 1;
    grid-row-end: 2;
    
    /* Краткие записи */
    grid-column: 1 / 3;         /* То же что grid-column-start / end */
    grid-column: span 2;        /* Занять 2 колонки */
    grid-row: 1 / span 2;       /* Занять 2 строки начиная с 1 */
    
    /* Именованные линии */
    grid-column: col1 / col3;
    
    /* Именованные области */
    grid-area: header;          /* Из grid-template-areas */
    
    /* Индивидуальное выравнивание */
    justify-self: stretch;      /* Как у контейнера (по умолчанию) */
    justify-self: start;
    justify-self: center;
    justify-self: end;
    
    align-self: stretch;
    align-self: start;
    align-self: center;
    align-self: end;
    
    place-self: center;         /* align-self + justify-self */
}
```

### 📱 Примеры макетов
```css
/* Карточки в ряд (flexbox) */
.карточки-контейнер {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    justify-content: center;
}

.карточка {
    flex: 1 1 300px; /* Минимум 300px, растягиваются равномерно */
    max-width: 400px;
}

/* Сетка карточек (grid) */
.сетка-карточек {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
}

/* Holy Grail Layout (grid) */
.holy-grail {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header header"
        "nav main aside"
        "footer footer footer";
    min-height: 100vh;
}

.holy-grail header { grid-area: header; }
.holy-grail nav { grid-area: nav; }
.holy-grail main { grid-area: main; }
.holy-grail aside { grid-area: aside; }
.holy-grail footer { grid-area: footer; }

/* Мобильная навигация (flexbox) */
.мобильная-навигация {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
}

.мобильная-навигация .лого { flex: 0 0 auto; }
.мобильная-навигация .меню { flex: 1 1 auto; }
.мобильная-навигация .иконки { flex: 0 0 auto; }
```

---

## 📱 ОТЗЫВЧИВЫЙ ДИЗАЙН

### 🖥️ Media Queries
```css
/* Базовый синтаксис */
@media тип-медиа (условия) {
    /* Стили */
}

/* Типы медиа */
@media all { /* Все устройства (по умолчанию) */ }
@media screen { /* Экранные устройства */ }
@media print { /* При печати */ }
@media speech { /* Скринридеры */ }

/* Логические операторы */
@media screen and (min-width: 768px) { /* И */ }
@media screen, print { /* Или */ }
@media not screen { /* Отрицание */ }
@media only screen and (min-width: 768px) { /* Для старых браузеров */ }

/* Основные breakpoints */
@media (max-width: 575.98px) { /* Extra small (<576px) */ }
@media (min-width: 576px) { /* Small (≥576px) */ }
@media (min-width: 768px) { /* Medium (≥768px) */ }
@media (min-width: 992px) { /* Large (≥992px) */ }
@media (min-width: 1200px) { /* Extra large (≥1200px) */ }
@media (min-width: 1400px) { /* XXL (≥1400px) */ }

/* Ориентация устройства */
@media (orientation: portrait) { /* Портретная */ }
@media (orientation: landscape) { /* Альбомная */ }

/* Плотность пикселей */
@media (-webkit-min-device-pixel-ratio: 2),
       (min-resolution: 192dpi) { /* Retina дисплеи */ }

/* Темная тема */
@media (prefers-color-scheme: dark) {
    body {
        background-color: #121212;
        color: #ffffff;
    }
}

/* Уменьшенное движение */
@media (prefers-reduced-motion: reduce) {
    * {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
```

### 📐 Отзывчивые единицы измерения
```css
.единицы {
    /* Абсолютные единицы */
    width: 300px;          /* Пиксели */
    width: 10cm;           /* Сантиметры */
    width: 100mm;          /* Миллиметры */
    width: 4in;            /* Дюймы */
    width: 100pt;          /* Точки (1pt = 1/72in) */
    width: 10pc;           /* Пайки (1pc = 12pt) */
    
    /* Относительные единицы */
    width: 50%;            /* Проценты от родителя */
    
    /* Относительные к шрифту */
    width: 2em;            /* От размера шрифта элемента */
    width: 2rem;           /* От размера шрифта корня */
    
    /* Viewport единицы */
    width: 50vw;           /* 50% ширины viewport */
    height: 100vh;         /* 100% высоты viewport */
    width: 50vmin;         /* 50% от меньшей стороны */
    width: 50vmax;         /* 50% от большей стороны */
    
    /* Единицы для текста */
    font-size: 1ch;        /* Ширина символа "0" */
    line-height: 1lh;      /* Высота строки элемента */
    
    /* Современные единицы */
    width: min(100%, 500px);      /* Минимальное из значений */
    width: max(50%, 300px);       /* Максимальное из значений */
    width: clamp(300px, 50%, 800px); /* Мин - предпочтительное - макс */
    
    /* Относительные к контейнеру */
    width: 50cqw;          /* Проценты от ширины контейнера */
    height: 50cqh;         /* Проценты от высоты контейнера */
}
```

### 📱 Mobile First подход
```css
/* Базовые стили для мобильных */
body {
    font-size: 16px;
    line-height: 1.5;
}

.container {
    width: 100%;
    padding: 0 15px;
    margin: 0 auto;
}

/* Планшеты (≥768px) */
@media (min-width: 768px) {
    .container {
        max-width: 720px;
    }
    
    .grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
    }
}

/* Десктопы (≥992px) */
@media (min-width: 992px) {
    .container {
        max-width: 960px;
    }
    
    .grid {
        grid-template-columns: repeat(3, 1fr);
    }
    
    .sidebar {
        display: block; /* Показываем на десктопе */
    }
}

/* Большие экраны (≥1200px) */
@media (min-width: 1200px) {
    .container {
        max-width: 1140px;
    }
    
    .grid {
        grid-template-columns: repeat(4, 1fr);
    }
}
```

### 🖼️ Отзывчивые изображения
```html
<!-- Атрибут srcset -->
<img src="small.jpg"
     srcset="small.jpg 400w,
             medium.jpg 800w,
             large.jpg 1200w"
     sizes="(max-width: 600px) 400px,
            (max-width: 1000px) 800px,
            1200px"
     alt="Описание">

<!-- Picture элемент -->
<picture>
    <source media="(min-width: 1200px)" srcset="large.jpg">
    <source media="(min-width: 768px)" srcset="medium.jpg">
    <img src="small.jpg" alt="Описание">
</picture>

<!-- Retina изображения -->
<img src="image.jpg" 
     srcset="image.jpg 1x,
             image@2x.jpg 2x,
             image@3x.jpg 3x"
     alt="Описание">
```

---

## 🎭 АНИМАЦИИ И ТРАНСФОРМАЦИИ

### ✨ Трансформации (Transform)
```css
.трансформации {
    /* Смещение */
    transform: translateX(100px);      /* По горизонтали */
    transform: translateY(50px);       /* По вертикали */
    transform: translate(100px, 50px); /* Оба направления */
    
    /* Масштаб */
    transform: scaleX(1.5);           /* По горизонтали */
    transform: scaleY(0.5);           /* По вертикали */
    transform: scale(1.5);            /* Одинаково */
    transform: scale(1.5, 0.5);       /* Разные значения */
    
    /* Поворот */
    transform: rotate(45deg);         /* Углы в градусах */
    transform: rotate(0.5turn);       /* В оборотах */
    transform: rotate(3.14rad);       /* В радианах */
    
    /* Наклон */
    transform: skewX(15deg);          /* По горизонтали */
    transform: skewY(10deg);           /* По вертикали */
    transform: skew(15deg, 10deg);     /* Оба направления */
    
    /* Точка трансформации */
    transform-origin: center;         /* По центру (по умолчанию) */
    transform-origin: left top;       /* Левый верхний угол */
    transform-origin: 50% 50%;        /* Проценты */
    transform-origin: 20px 40px;      /* Пиксели */
    
    /* Множественные трансформации */
    transform: translate(50px, 50px) rotate(45deg) scale(1.2);
    
    /* 3D трансформации */
    transform: perspective(500px) rotateX(45deg);
    transform: rotateY(45deg);
    transform: rotate3d(1, 1, 1, 45deg);
    transform: translateZ(100px);
    
    /* Стиль 3D трансформации */
    transform-style: flat;            /* По умолчанию */
    transform-style: preserve-3d;     /* Сохранять 3D */
    
    /* Backface visibility */
    backface-visibility: visible;     /* По умолчанию */
    backface-visibility: hidden;      /* Скрыть обратную сторону */
}
```

### ⏱️ Переходы (Transition)
```css
.переходы {
    /* Какие свойства анимировать */
    transition-property: all;         /* Все свойства (по умолчанию) */
    transition-property: opacity, transform;
    transition-property: none;        /* Без анимации */
    
    /* Длительность */
    transition-duration: 0.3s;        /* Секунды */
    transition-duration: 300ms;       /* Миллисекунды */
    transition-duration: 1s, 0.5s;    /* Разная длительность для разных свойств */
    
    /* Функция времени */
    transition-timing-function: ease;           /* По умолчанию */
    transition-timing-function: linear;         /* Линейная */
    transition-timing-function: ease-in;        /* Ускорение в начале */
    transition-timing-function: ease-out;       /* Замедление в конце */
    transition-timing-function: ease-in-out;    /* Ускорение и замедление */
    transition-timing-function: cubic-bezier(0.1, 0.7, 1.0, 0.1); /* Кастомная */
    transition-timing-function: steps(4, jump-end); /* Ступенчатая */
    
    /* Задержка */
    transition-delay: 0s;            /* Без задержки (по умолчанию) */
    transition-delay: 0.5s;          /* Задержка полсекунды */
    transition-delay: 0s, 0.2s;      /* Разная задержка для свойств */
    
    /* Краткая запись */
    transition: all 0.3s ease 0s;   /* property duration timing-function delay */
    transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55);
    
    /* Пример использования */
    .кнопка {
        background-color: #007bff;
        transition: background-color 0.3s, transform 0.2s;
    }
    
    .кнопка:hover {
        background-color: #0056b3;
        transform: scale(1.05);
    }
}
```

### 🎬 Анимации (Animation)
```css
/* Определение анимации */
@keyframes имя-анимации {
    from { /* Начальное состояние */ }
    to { /* Конечное состояние */ }
}

@keyframes slide-in {
    0% { transform: translateX(-100%); }
    70% { transform: translateX(10px); }
    100% { transform: translateX(0); }
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

/* Применение анимации */
.анимируемый-элемент {
    /* Имя анимации */
    animation-name: slide-in;
    
    /* Длительность */
    animation-duration: 1s;
    
    /* Функция времени */
    animation-timing-function: ease-out;
    
    /* Задержка */
    animation-delay: 0.5s;
    
    /* Количество повторений */
    animation-iteration-count: 1;      /* Один раз (по умолчанию) */
    animation-iteration-count: 3;      /* Три раза */
    animation-iteration-count: infinite; /* Бесконечно */
    
    /* Направление */
    animation-direction: normal;       /* От начала к концу (по умолчанию) */
    animation-direction: reverse;      /* От конца к началу */
    animation-direction: alternate;    /* Чередовать */
    animation-direction: alternate-reverse; /* Чередовать в обратном порядке */
    
    /* Режим заполнения */
    animation-fill-mode: none;         /* Оставить как было (по умолчанию) */
    animation-fill-mode: forwards;     /* Остаться в конечном состоянии */
    animation-fill-mode: backwards;    /* Применить начальное состояние до начала */
    animation-fill-mode: both;         /* И forwards и backwards */
    
    /* Состояние воспроизведения */
    animation-play-state: running;     /* Воспроизводится (по умолчанию) */
    animation-play-state: paused;      /* На паузе */
    
    /* Краткая запись */
    animation: slide-in 1s ease-out 0.5s 3 alternate both;
    /* name duration timing-function delay iteration-count direction fill-mode */
    
    /* Каскадные анимации */
    animation: slide-in 1s, pulse 2s 1s infinite;
}
```

### 🎯 Примеры анимаций
```css
/* Loading spinner */
@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #f3f3f3;
    border-top: 4px solid #3498db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

/* Fade in */
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

.fade-in {
    animation: fadeIn 0.5s ease-out;
}

/* Bounce */
@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-20px); }
}

.bounce {
    animation: bounce 0.5s ease infinite;
}

/* Slide up modal */
@keyframes slideUp {
    from { 
        opacity: 0;
        transform: translateY(100px);
    }
    to { 
        opacity: 1;
        transform: translateY(0);
    }
}

.modal {
    animation: slideUp 0.3s ease-out;
}
```

---

## 🏗️ CSS МЕТОДОЛОГИИ

### 🧱 БЭМ (Block Element Modifier)
```css
/* Блок */
.button { /* Стили кнопки */ }

/* Элемент блока */
.button__icon { /* Иконка внутри кнопки */ }
.button__text { /* Текст внутри кнопки */ }

/* Модификатор */
.button--large { /* Большая кнопка */ }
.button--disabled { /* Неактивная кнопка */ }
.button--primary { /* Основной стиль */ }

/* HTML структура */
<button class="button button--primary button--large">
    <span class="button__icon">🔔</span>
    <span class="button__text">Уведомления</span>
</button>

/* Пример компонента */
.card { /* Блок карточки */ }
.card__image { /* Изображение в карточке */ }
.card__title { /* Заголовок карточки */ }
.card__description { /* Описание карточки */ }
.card__footer { /* Футер карточки */ }

.card--featured { /* Выделенная карточка */ }
.card--dark { /* Темная тема карточки */ }
.card--horizontal { /* Горизонтальная карточка */ }
```

### 🎭 OOCSS (Object Oriented CSS)
```css
/* Структурные классы */
.container { width: 100%; max-width: 1200px; margin: 0 auto; }
.grid { display: grid; gap: 20px; }
.flex { display: flex; }
.flex-center { display: flex; align-items: center; justify-content: center; }

/* Скиновые классы */
.btn { padding: 10px 20px; border: none; cursor: pointer; }
.btn-primary { background: blue; color: white; }
.btn-secondary { background: gray; color: white; }
.btn-rounded { border-radius: 50px; }

/* Пример использования */
<button class="btn btn-primary btn-rounded">Кнопка</button>
<div class="container flex flex-center">Контент</div>
```

### 📐 SMACSS (Scalable Modular Architecture)
```css
/* Base правила */
html, body { margin: 0; padding: 0; }
a { color: #0066cc; }
h1, h2, h3 { margin-top: 0; }

/* Layout правила */
.l-header { grid-area: header; }
.l-main { grid-area: main; }
.l-sidebar { grid-area: sidebar; }
.l-footer { grid-area: footer; }

/* Module правила */
.module { padding: 20px; }
.module-title { font-size: 1.5rem; }
.module-content { margin-top: 10px; }

/* State правила */
.is-hidden { display: none; }
.is-active { background: yellow; }
.is-disabled { opacity: 0.5; cursor: not-allowed; }

/* Theme правила */
.theme-dark { background: #222; color: #fff; }
.theme-light { background: #fff; color: #222; }
```

### 🎯 ITCSS (Inverted Triangle CSS)
```css
/* Settings: переменные и настройки */
:root {
    --color-primary: #007bff;
    --spacing-unit: 8px;
}

/* Tools: миксины и функции */
@mixin media($breakpoint) { /* ... */ }
@function spacing($multiplier) { /* ... */ }

/* Generic: сброс и нормализация */
*, *::before, *::after { box-sizing: border-box; }

/* Elements: стили тегов */
h1 { font-size: 2rem; }
a { text-decoration: none; }

/* Objects: структурные классы */
.o-container { max-width: 1200px; margin: 0 auto; }
.o-grid { display: grid; }

/* Components: компоненты UI */
.c-button { padding: 10px 20px; }
.c-card { border: 1px solid #ddd; }

/* Utilities: вспомогательные классы */
.u-text-center { text-align: center; }
.u-mt-20 { margin-top: 20px; }
.u-hidden { display: none; }
```

---

## 🚀 СОВРЕМЕННЫЕ ВОЗМОЖНОСТИ

### 🎨 CSS Custom Properties (переменные)
```css
:root {
    /* Основные цвета */
    --color-primary: #007bff;
    --color-secondary: #6c757d;
    --color-success: #28a745;
    
    /* Типографика */
    --font-family-base: 'Roboto', sans-serif;
    --font-size-base: 16px;
    --line-height-base: 1.5;
    
    /* Отступы */
    --spacing-xs: 4px;
    --spacing-sm: 8px;
    --spacing-md: 16px;
    --spacing-lg: 32px;
    
    /* Тени */
    --shadow-sm: 0 1px 3px rgba(0,0,0,0.12);
    --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
    
    /* Анимации */
    --transition-fast: 150ms ease;
    --transition-base: 300ms ease;
    
    /* Контейнеры */
    --container-width: 1200px;
    --container-padding: 15px;
}

/* Использование */
.element {
    color: var(--color-primary);
    font-family: var(--font-family-base);
    margin: var(--spacing-md);
    transition: transform var(--transition-base);
}

/* Локальные переменные */
.card {
    --card-bg: white;
    --card-shadow: var(--shadow-sm);
    
    background: var(--card-bg);
    box-shadow: var(--card-shadow);
}

/* Динамическое изменение через JavaScript */
document.documentElement.style.setProperty('--color-primary', '#ff0000');

/* Fallback значения */
.element {
    color: var(--color-custom, #000); /* Если --color-custom не определена */
}
```

### 📐 Container Queries
```css
/* Определение контейнера */
.card-container {
    container-type: inline-size;
    container-name: card;
}

/* Запросы к контейнеру */
@container card (min-width: 400px) {
    .card {
        display: flex;
        gap: 20px;
    }
    
    .card__image {
        flex: 0 0 150px;
    }
}

@container card (max-width: 399px) {
    .card__image {
        width: 100%;
        height: 200px;
        object-fit: cover;
    }
}

/* Короткая запись */
.component {
    container: sidebar / inline-size;
}

@container sidebar (width > 300px) {
    .component__content {
        display: grid;
        grid-template-columns: 1fr 1fr;
    }
}

/* Единицы измерения контейнера */
.component {
    width: 50cqw; /* 50% ширины контейнера */
    height: 30cqh; /* 30% высоты контейнера */
    font-size: 5cqi; /* 5% от inline-size контейнера */
}
```

### 🎭 Современные селекторы
```css
/* :is() - группировка */
:is(h1, h2, h3) {
    margin-top: 0;
}

/* :where() - группировка с нулевой специфичностью */
:where(.card, .widget) h2 {
    color: blue;
}

/* :has() - родительский селектор */
.card:has(.card__image) {
    border: 2px solid blue;
}

div:has(+ p) {
    margin-bottom: 0;
}

/* :focus-visible - только при фокусе с клавиатуры */
button:focus-visible {
    outline: 2px solid blue;
}

/* :autofill - для автозаполненных полей */
input:autofill {
    background-color: #fffacd;
}

/* :in-range / :out-of-range */
input:in-range {
    background-color: #d4edda;
}

input:out-of-range {
    background-color: #f8d7da;
}

/* :empty - пустые элементы */
.message:empty {
    display: none;
}

/* :blank - элементы с пустым или пробельными значениями */
textarea:blank {
    border-color: #ffcc00;
}
```

### 🎨 Современные свойства
```css
.современные-свойства {
    /* Aspect Ratio */
    aspect-ratio: 16 / 9;
    aspect-ratio: 1 / 1; /* Квадрат */
    
    /* Accent Color */
    accent-color: #007bff; /* Для чекбоксов, радио, range */
    
    /* Backdrop Filter */
    backdrop-filter: blur(10px) brightness(0.8);
    
    /* Gap для flexbox */
    display: flex;
    gap: 20px; /* Теперь работает в flexbox */
    
    /* Content Visibility */
    content-visibility: auto; /* Ленивая загрузка */
    
    /* Scroll Snap */
    scroll-snap-type: y mandatory;
    
    /* Logical Properties */
    margin-inline-start: 10px; /* margin-left для LTR, margin-right для RTL */
    padding-block: 20px; /* padding-top + padding-bottom */
    
    /* Masonry Layout */
    grid-template-rows: masonry;
    
    /* Subgrid */
    display: grid;
    grid-template-columns: subgrid;
}
```

### 🎯 Лучшие практики и оптимизация
```css
/* 1. Используйте CSS-переменные для тем */
:root[data-theme="dark"] {
    --bg-color: #1a1a1a;
    --text-color: #ffffff;
}

/* 2. Оптимизация анимаций */
.оптимизированная-анимация {
    transform: translate3d(0, 0, 0); /* Аппаратное ускорение */
    will-change: transform; /* Предупреждаем браузер */
}

/* 3. CSS Grid для сложных макетов */
.layout {
    display: grid;
    grid-template-columns: 
        [full-start] minmax(1rem, 1fr) 
        [content-start] minmax(0, 1200px) [content-end]
        minmax(1rem, 1fr) [full-end];
}

/* 4. Контейнерные запросы вместо медиа-запросов */
@container (min-width: 400px) {
    .компонент { /* стили */ }
}

/* 5. CSS Nesting (новинка!) */
.card {
    &__title {
        font-size: 1.5rem;
        
        &:hover {
            color: blue;
        }
    }
    
    @media (min-width: 768px) {
        display: flex;
    }
}

/* 6. CSS Layers для контроля каскада */
@layer base, components, utilities;

@layer base {
    /* стили с низким приоритетом */
}

@layer utilities {
    /* стили с высоким приоритетом */
}

/* 7. Производительность */
.быстрые-стили {
    /* Используйте transform вместо top/left для анимаций */
    transform: translateX(100px); /* Быстрее чем left: 100px */
    
    /* Избегайте изменений layout */
    opacity: 0.5; /* Только композиция, не layout */
    
    /* Используйте contain для изоляции */
    contain: layout style paint;
}
```

---

## 🎓 ЗАКЛЮЧЕНИЕ

### 📊 Ключевые концепции

**HTML**:
- Семантическая разметка для доступности и SEO
- Прогрессивное улучшение как философия
- Разделение структуры (HTML), оформления (CSS) и поведения (JS)

**CSS**:
- Каскадность, наследование и специфичность
- Mobile First и отзывчивый дизайн
- Современные макеты (Flexbox, Grid, Container Queries)

### 🔧 Основные инструменты
- **Браузерные DevTools** - отладка и профилирование
- **CSS препроцессоры** - Sass, Less, Stylus
- **Постпроцессоры** - PostCSS, Autoprefixer
- **CSS-in-JS** - Styled Components, Emotion
- **Фреймворки** - Bootstrap, Tailwind CSS, Bulma

### 🎯 Современные тенденции
1. **Utility-First CSS** (Tailwind) - компоненты через утилитарные классы
2. **CSS-in-JS** - стили как часть компонентной архитектуры
3. **Atomic CSS** - минимальные переиспользуемые стили
4. **CSS Modules/Scope** - изоляция стилей компонентов
5. **Дизайн-системы** - согласованный дизайн через переменные и токены

### 📚 Ресурсы для изучения
- **MDN Web Docs** - документация по HTML/CSS
- **CSS-Tricks** - статьи и руководства
- **Can I Use** - поддержка браузерами
- **CodePen** - эксперименты и примеры
- **CSS Guidelines** - лучшие практики

### 💡 Советы для начинающих
1. **Начните с семантической HTML-разметки**
2. **Изучите CSS Box Model и позиционирование**
3. **Освойте Flexbox и Grid для макетов**
4. **Придерживайтесь Mobile First подхода**
5. **Тестируйте на реальных устройствах**
6. **Не забывайте про доступность**
7. **Следите за производительностью**
8. **Изучайте современные спецификации**

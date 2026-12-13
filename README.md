# Учебная практика — Goblin Cage Store

Интернет-магазин лавки клеток «Goblin Cage Store»: витрина, каталог с фильтрами, карточка товара, корзина, оформление заказа и форма заявки на купон.

Проект выполнен в рамках учебной практики: клиент на **React + Redux Toolkit**, собственный **Express + Sequelize + SQLite** бэкенд, сборка на **Vite**.

![Главная страница](docs/screenshots/01-home.jpg)

## Стек

| Слой | Технологии |
| --- | --- |
| Фронтенд | React 18, Redux Toolkit, React Router 6, react-hook-form, CSS Modules |
| Сборка | Vite 6 |
| Бэкенд | Node.js, Express 4, Sequelize 6, SQLite 3, CORS |
| Данные | SQLite-база с 4 категориями и 14 товарами, картинки раздаются статикой Express |

## Возможности

- Главная страница с хиро-блоком, категориями, распродажей и блоком контактов.
- Каталог товаров с фильтрами по цене, скидке и сортировкой, скелетонами загрузки и пустыми состояниями.
- Страницы категорий и карточки товара с галереей, характеристиками и кнопкой «в корзину».
- Корзина на Redux Toolkit с сохранением в `localStorage`, изменением количества и подсчётом скидки.
- Оформление заказа и заявка на купон через `react-hook-form` с валидацией и отправкой на бэкенд.
- Адаптивная вёрстка, кастомная типографика, 404-страница, плавные переходы между страницами.

## Скриншоты

| Экран | Экран |
| --- | --- |
| ![Категории](docs/screenshots/02-categories.jpg) | ![Каталог](docs/screenshots/03-catalog.jpg) |
| ![Категория](docs/screenshots/04-category.jpg) | ![Товар](docs/screenshots/05-product.jpg) |
| ![Распродажа](docs/screenshots/06-sale.jpg) | ![Корзина](docs/screenshots/07-cart.jpg) |
| ![Оформление](docs/screenshots/08-checkout.jpg) | ![Успех](docs/screenshots/09-success.jpg) |

Мобильная версия: [docs/screenshots/10-mobile.jpg](docs/screenshots/10-mobile.jpg).

## Структура репозитория

```
.
├── index.html              # HTML-точка входа Vite
├── vite.config.js
├── src/
│   ├── api/                # тонкий слой над REST-API бэкенда
│   ├── components/         # переиспользуемые компоненты (Header, ProductCard, Filters, …)
│   ├── pages/              # страницы маршрутов
│   ├── store/              # слайсы Redux Toolkit: products, cart
│   ├── hooks/              # useProductFilters
│   ├── styles/             # подключение шрифтов
│   └── assets/             # изображения и шрифты
├── backend/                # Express + Sequelize + SQLite
│   ├── index.js            # точка входа, порт 3333
│   ├── routes/             # categories, products, sale, order
│   ├── database/           # подключение и модели Sequelize
│   ├── public/             # картинки категорий и товаров
│   └── database.sqlite     # база с ассортиментом лавки
├── docs/screenshots/       # скриншоты для README
├── dist/                   # собранная production-версия фронтенда
├── tools/                  # генерация иллюстраций и наполнение базы
└── _art/                   # исходники иллюстраций (HTML + PNG)
```

## Запуск

Нужны Node.js 18+ и pnpm (или npm).

### 1. Бэкенд

```bash
cd backend
npm install
npm run dev
```

API поднимется на `http://localhost:3333`. База `database.sqlite` уже наполнена, дополнительная подготовка не нужна. Пересоздать данные можно скриптом `tools/seed.py`.

### 2. Фронтенд

```bash
npm install
npm run dev
```

Приложение откроется на `http://127.0.0.1:5173`. Адрес API задаётся переменной окружения `VITE_API_URL` (по умолчанию `http://localhost:3333`).

### Сборка

```bash
npm run build     # результат в dist/
npm run preview   # локальный просмотр сборки
```

## API

| Метод | Путь | Назначение |
| --- | --- | --- |
| GET | `/categories/all` | все категории |
| GET | `/categories/:id` | товары категории |
| GET | `/products/all` | все товары |
| GET | `/products/:id` | один товар (массив из одного элемента) |
| POST | `/sale/send` | заявка на купон |
| POST | `/order/send` | оформление заказа |

## Примечания

- `backend/.gitignore` исключает `node_modules`; корневой `.gitignore` дополнительно закрывает `.env`-файлы и мусор сборки.
- Иллюстрации товаров и категорий сгенерированы скриптами из `tools/` и лежат в `_art/` — их можно пересобрать командой `node tools/build-art.mjs`.
- Проект учебный: платежи, авторизация и реальная доставка не реализованы.

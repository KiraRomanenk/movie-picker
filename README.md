# КіноПідбір

> Вебзастосунок підбору фільмів за настроєм, жанром, роками випуску та рейтингом, з реєстрацією користувачів і персональними списками «Обране» та «Переглянуте».

---

## Автор

- **ПІБ**: Романенко Кіра Олексіївна
- **Група**: ФеІ-24
- **Керівник**: Галяткін Олександр Олександрович, асистент
- **Дата виконання**: грудень 2026

---

## Загальна інформація

- **Тип проєкту**: Вебсайт (клієнт-серверний застосунок), курсова робота
- **Мова програмування**: JavaScript (Node.js + React)
- **Фреймворки / Бібліотеки**: React (Vite), React Router, Express, pg, bcryptjs, jsonwebtoken, cors, dotenv
- **База даних**: PostgreSQL 16 (у Docker)
- **Джерело даних про фільми**: [TMDB API](https://developer.themoviedb.org/docs)

---

## Опис функціоналу

- 🎭 Підбір фільмів за настроєм (поплакати, посміятись, закохатись, полякатись, адреналін, помріяти) або за жанром
- 📅 Обмеження за роками випуску та мінімальним рейтингом
- 🔥 Банер і добірка фільмів, які зараз у тренді
- 🎞️ Сторінка фільму: опис, актори, трейлер, відгуки з TMDB, переклад відгуків українською
- 🔐 Реєстрація та вхід користувачів (пароль зберігається як хеш bcrypt, автентифікація за токеном JWT)
- ❤️ Списки «Обране» та «Переглянуте», які зберігаються в PostgreSQL і доступні з будь-якого пристрою
- 💾 У localStorage браузера зберігається лише токен автентифікації

Як розподілено дані:

| Де зберігається | Що саме |
|---|---|
| PostgreSQL | облікові записи (`users`), обрані фільми (`favorites`), переглянуті фільми (`watched`) |
| localStorage | ключ `token` (токен авторизації) |
| TMDB API | назви, постери, описи, актори, трейлери (у базу не копіюються, зберігаються лише ідентифікатори фільмів) |

---

## 🧱 Опис основних класів / файлів

### Серверна частина (`server/`)

| Файл | Призначення |
|---|---|
| `index.js` | Точка входу сервера: маршрути `/api/trending`, `/api/discover`, `/api/movie/:id`, `/api/translate`, таблиця відповідності настроїв і жанрів |
| `auth.js` | Реєстрація, вхід, перевірка токена (`requireAuth`) |
| `lists.js` | Маршрути списків «Обране» та «Переглянуте» |
| `db.js` | Пул з'єднань із PostgreSQL |
| `initDb.js` | Створення таблиць за `schema.sql` (`npm run initdb`) |
| `schema.sql` | SQL-скрипт таблиць `users`, `favorites`, `watched` |
| `.env.example` | Шаблон змінних середовища |

### Клієнтська частина (`client/src/`)

| Файл | Призначення |
|---|---|
| `main.jsx` | Точка входу: підключення маршрутизатора та контексту автентифікації |
| `App.jsx` | Верхнє меню та маршрути сторінок |
| `pages/Home.jsx` | Головна сторінка: банер, тренди, форма підбору, результати |
| `pages/MovieDetails.jsx` | Сторінка фільму: опис, актори, трейлер, відгуки, кнопки списків |
| `pages/AuthPage.jsx` | Форма входу та реєстрації |
| `pages/MovieList.jsx` | Сторінки «Обране» та «Переглянуте» |
| `components/MovieCard.jsx` | Картка фільму |
| `components/Icon.jsx` | Власні SVG-іконки |
| `context/AuthContext.jsx` | Стан авторизації та робота з токеном у localStorage |
| `App.css`, `index.css` | Стилі застосунку |

---

## Як запустити проєкт "з нуля"

### 1. Встановлення інструментів

- Node.js v18 або новіша + npm
- Docker Desktop (для PostgreSQL)
- Git
- Ключ TMDB API: зареєструйтеся на [themoviedb.org](https://www.themoviedb.org) → Settings → API

### 2. Клонування репозиторію

```bash
git clone https://github.com/KiraRomanenk/movie-picker.git
cd movie-picker
```

### 3. Запуск PostgreSQL у Docker

Запустіть Docker Desktop і дочекайтеся статусу «Engine running», потім виконайте (одним рядком):

```bash
docker run --name movie-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=moviedb -p 5433:5432 -v movie-db-data:/var/lib/postgresql/data --restart unless-stopped -d postgres:16
```

### 4. Встановлення залежностей

```bash
# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

### 5. Створення `.env` файлу

Створіть файл `server/.env` за зразком `server/.env.example`:

```
TMDB_API_KEY=ваш_ключ_tmdb
PORT=5000
DATABASE_URL=postgres://postgres:postgres@localhost:5433/moviedb
JWT_SECRET=довгий_випадковий_рядок_латиницею
```

### 6. Створення таблиць

```bash
cd server
npm run initdb
```

Очікуваний результат: `Таблиці створено (або вони вже існують).`

### 7. Запуск

```bash
# Backend (термінал 1)
cd server
npm run dev

# Frontend (термінал 2)
cd client
npm run dev
```

Сайт буде доступний за адресою **http://localhost:5173/**. Запити до `/api` клієнт автоматично перенаправляє на сервер (`http://localhost:5000`).

---

## 🔌 API приклади

Усі маршрути, крім `/api/auth/register`, `/api/auth/login`, `/api/trending`, `/api/discover`, `/api/movie/:id` та `/api/translate`, потребують заголовка `Authorization: Bearer <token>`.

### 🔐 Авторизація

**POST /api/auth/register**

```json
{
  "name": "Кіра",
  "email": "user@example.com",
  "password": "123456"
}
```

**Response (201):**

```json
{
  "token": "jwt_token_here",
  "user": { "id": 1, "name": "Кіра", "email": "user@example.com" }
}
```

**POST /api/auth/login**

```json
{
  "email": "user@example.com",
  "password": "123456"
}
```

**GET /api/auth/me** повертає поточного користувача за токеном.

---

### Фільми

**GET /api/trending** — фільми, які зараз у тренді.

**GET /api/discover** — підбір за параметрами:

| Параметр | Опис |
|---|---|
| `mood` | настрій: `cry`, `laugh`, `love`, `scare`, `adrenaline`, `dream` (має пріоритет над `genre`) |
| `genre` | ідентифікатор жанру TMDB, наприклад `35` (комедія) |
| `yearFrom`, `yearTo` | діапазон років випуску |
| `minRating` | мінімальний рейтинг (0-10) |

Приклад: `/api/discover?mood=cry&yearFrom=2010&minRating=7`

**GET /api/movie/:id** — деталі фільму: актори, трейлер, відгуки.

**POST /api/translate** — переклад тексту відгуку українською.

```json
{ "text": "Great movie!" }
```

---

### Списки (потрібен токен)

`:type` має значення `favorites` (обране) або `watched` (переглянуте).

**GET /api/lists/status/:movieId**

Чи є фільм в обраному та переглянутому поточного користувача.

**GET /api/lists/:type**

Отримати список фільмів користувача.

**POST /api/lists/:type/:movieId**

Додати фільм у список.

**DELETE /api/lists/:type/:movieId**

Прибрати фільм зі списку.

---

## Інструкція для користувача

1. **Головна сторінка**:
   - угорі банер із фільмом у тренді, нижче рядок «У тренді»
   - блок «Підбір за параметрами»: оберіть настрій **або** жанр (вони взаємно виключають один одного), за потреби вкажіть роки й мінімальний рейтинг та натисніть `Підібрати`
2. **Картка фільму**: клікніть на постер, щоб відкрити сторінку фільму з описом, акторами, трейлером і відгуками. Кнопка `Перекласти українською` під відгуком перекладає його.
3. **Реєстрація та вхід**: кнопка `Увійти` у верхньому меню → `Зареєструватися`.
4. **Після входу**:
   - `В обране` додає фільм у список «Обране»
   - `Позначити переглянутим` додає фільм у список «Переглянуте»
   - сторінки «Обране» та «Переглянуте» доступні у верхньому меню
   - повторне натискання на кнопку прибирає фільм зі списку
5. **Вихід**: кнопка `Вийти` у верхньому меню (токен видаляється з localStorage).

---

## Приклади / скриншоти

Головна сторінка:

![Головна сторінка](screenshots/01-home.png)

Підбір за настроєм:

![Вибір настрою](screenshots/02-mood.png)

Результати підбору:

![Результати підбору](screenshots/03-results.png)

Сторінка фільму:

![Сторінка фільму](screenshots/04-movie.png)

Список «Обране»:

![Обране](screenshots/05-favorites.png)

Вхід і реєстрація:

![Форма входу](screenshots/06-login.png)

Таблиці PostgreSQL (запис у `users`, `favorites`, `watched`):

![Дані в PostgreSQL](screenshots/07-postgres.png)

localStorage (токен у DevTools):

![localStorage](screenshots/08-localstorage.png)

---

## Проблеми і рішення

| Проблема | Рішення |
|---|---|
| `ECONNREFUSED` під час `npm run initdb` або запуску сервера | Запустіть Docker Desktop, перевірте `docker ps` (контейнер `movie-db` має мати статус `Up`) і що порт у `DATABASE_URL` збігається з портом у команді запуску |
| `port is already allocated` | Замініть `5433:5432` на `5434:5432` у команді запуску Docker і порт у `DATABASE_URL` |
| Після перезавантаження комп'ютера не працює база | Запустіть Docker Desktop, потім `docker start movie-db` |
| «Не вдалося завантажити фільми» або порожня головна | Перевірте, що сервер запущено на порту 5000 і що в `server/.env` вказано правильний `TMDB_API_KEY` |
| Помилка 401 або «Недійсний токен» | Вийдіть і увійдіть знову; перевірте, що `JWT_SECRET` у `.env` не змінювався |
| Не працює переклад відгуків | Переклад використовує неофіційну точку Google Translate, яка може бути тимчасово недоступною; фільми й списки при цьому працюють |

---

## Використані джерела / література

- [React](https://react.dev) та [Vite](https://vite.dev): офіційна документація
- [Express](https://expressjs.com): офіційна документація
- [PostgreSQL 16](https://www.postgresql.org/docs/16/): офіційна документація
- [TMDB API](https://developer.themoviedb.org/docs): документація
- [MDN Web Docs](https://developer.mozilla.org): JavaScript, Fetch API, localStorage
- [JWT.io](https://jwt.io): опис формату токена

---

This product uses the TMDB API but is not endorsed or certified by TMDB.
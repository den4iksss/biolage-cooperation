# Biolage Professional — страница «Сотрудничество»

Демо-лендинг для партнёров бренда Biolage. Чистая статика: `index.html` + папка `images/`.
Никакой сборки и зависимостей — открывается двойным кликом по `index.html`.

## Структура

```
biolage-cooperation/
├── index.html      — вся страница (HTML + CSS + JS внутри)
├── images/         — изображения (см. инструкцию внутри)
├── .nojekyll       — чтобы GitHub Pages не обрабатывал файлы
└── README.md
```

## Как добавить картинки

Положите в папку `images/` файлы с именами: `hero-spa.jpg`, `about-brand.jpg`,
`spa-products.jpg`, `spa-mini-1.jpg`, `spa-mini-2.jpg`, `testimonial.jpg`.
Подробности — в `images/КАК-ДОБАВИТЬ-КАРТИНКИ.txt`.

## Как выложить на GitHub Pages

1. Создайте новый пустой репозиторий на github.com (например `biolage-cooperation`).
2. Выполните в этой папке:

   ```bash
   git remote add origin https://github.com/ВАШ-ЛОГИН/biolage-cooperation.git
   git branch -M main
   git push -u origin main
   ```

3. На GitHub: **Settings → Pages → Branch: `main` / root → Save**.
4. Через минуту сайт будет доступен по адресу:
   `https://ВАШ-ЛОГИН.github.io/biolage-cooperation/`

## Альтернатива — Netlify Drop

Перетащите папку целиком на https://app.netlify.com/drop — ссылка появится сразу.

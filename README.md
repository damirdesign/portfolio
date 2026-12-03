# Дамир Омар — портфолио веб-дизайнера

Статический сайт без сборки: `index.html`, `data.js`, папка `img/`, `resume-damir-omar.pdf`.
Кейсы, креативы, посты и презентации хранятся в `data.js`.

## Вариант 1. Cloudflare Pages (адрес вида имя.pages.dev, как у референсов)
1. Зарегистрируйтесь на dash.cloudflare.com.
2. Workers & Pages → Create → Pages → Upload assets (или «Drag and drop your files»).
3. Введите имя проекта, например `damiromar` — адрес будет `damiromar.pages.dev`.
4. Перетащите папку с сайтом (распакованную, не архив) и нажмите Deploy.

## Вариант 2. GitHub Pages
1. Создайте публичный репозиторий, например `portfolio`.
2. Add file → Upload files → перетащите все файлы и папку `img`, затем Commit changes.
3. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. Сайт откроется по адресу `https://ВАШ-ЛОГИН.github.io/portfolio/`.

## Как добавить цифры результатов
В `data.js` у нужного кейса заполните `kpi`, например:
`kpi:[['340','заявок за запуск'],['12%','конверсия'],['450 ₸','стоимость лида']]`

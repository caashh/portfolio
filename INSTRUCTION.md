# Подготовка к зачёту

## 1. Открыть сайт

Распакуй архив. Открой папку portfolio в VS Code. Запусти index.html двойным кликом либо через расширение Live Server. В последнем случае нажми правой кнопкой на index.html и выбери Open with Live Server.

## 2. Загрузить на GitHub

Перед публикацией проверь, что готов открыть общий доступ к своей фотографии, ФИО, номеру и отчётам. Публичный репозиторий и сайт будут доступны другим людям. Отчёты и паспорт можно предоставлять преподавателю отдельно, если он разрешит; при удалении reports/ нужно убрать ссылки на скачивание из исходных данных и JS.

1. Войди на github.com, создай новый публичный репозиторий `portfolio` (без README, .gitignore и лицензии, они уже есть или не нужны).
2. Открой терминал VS Code в папке проекта. Если Git ещё не установлен, установи его с git-scm.com.
3. Выполни команды по очереди. Вместо USERNAME подставь свой логин GitHub.

```bash
git init -b main
git add index.html css assets reports .nojekyll .gitignore
git commit -m "Add portfolio layout and practice materials"
git add js src
git commit -m "Add gallery filters, form and table interactions"
git add README.md INSTRUCTION.md design docs PASSPORT.DOCX
git commit -m "Add project documentation and design layouts"
git remote add origin https://github.com/USERNAME/portfolio.git
git push -u origin main
```

Если Git требует имя и email, введи `git config user.name "Ilya Zadorozhny"` и `git config user.email "ТВОЙ_EMAIL"`, затем повтори commit. Можно использовать GitHub noreply email из Settings / Emails. При push войди в аккаунт через открывшееся окно авторизации.

В репозитории открой Settings / Pages. В разделе Build and deployment выбери Deploy from a branch, ветку main и папку /(root). Нажми Save. Когда публикация завершится, открой ссылку из Pages и проверь HTTPS (Enforce HTTPS, если доступно). Адрес обычно https://USERNAME.github.io/portfolio/.

Документация: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 3. Figma

В Figma создай Design file. Перетащи из design три файла desktop.svg, mobile.svg, states.svg на холст. Размести в отдельных фреймах, назови Desktop, Mobile, States. Это подготовленные векторные макеты, созданные по вёрстке, а не уже опубликованный Figma-файл. Сверь с docs/desktop.png и docs/mobile.png. При импорте часть текста может стать контурами; при необходимости замени его текстовыми слоями Arial/системным шрифтом. Для Inspect выдели кнопку или карточку, открой Dev Mode (или панель свойств Design, если Dev Mode недоступен), сделай скриншот размеров, заливки, шрифта, радиуса. Скопируй ссылку через Share и дай преподавателю доступ на просмотр. Добавь ссылку и скриншот в паспорт.

## 4. Обязательные проверки

- W3C: https://validator.w3.org/nu/ ; введи URL опубликованного сайта, нажми Check. Нужен результат 0 errors. Сделай скриншот.
- Chrome: F12 / Console, обнови страницу, проверь отсутствие ошибок, сделай скриншот.
- Chrome: F12 / Lighthouse, выбери Performance и Mobile, нажми Analyze page load. Требуется минимум 80. Сделай скриншот фактического результата.
- F12 / Toggle device toolbar: проверь 390, 768 и 1440 px, сделай скриншоты. На мобильном таблица прокручивается внутри своего блока.
- Открой сайт в Chrome, Firefox, Edge и Safari, если доступны. Запиши только реально проверенные результаты.
- Вставь три ссылки и результаты проверок в PASSPORT.DOCX. Любимый предмет не был указан, при необходимости допиши его сам.

## 5. Что показать на защите

1. Открыть сайт по HTTPS, показать фото, данные, галерею и мобильную версию.
2. Выбрать CSS, ввести Tailwind в поиск, открыть карточку и скачать отчёт.
3. Нажать Добавить работу. Отметить подтверждение, отправить пустую форму для демонстрации ошибки. Затем заполнить поля: название «Тестовая работа», email test@example.com, номер 12, категория CSS, описание «Проверка добавления карточки». Нажать Сохранить работу. Число карточек станет 14. Удалить тестовую карточку, число вернётся к 13.
4. В таблице нажать заголовок № практики, затем Выделить. Переключить тему. Обновить страницу, чтобы проверить localStorage.
5. Открыть src/script.js: объяснить querySelector (поиск DOM), createElement (создание), append (вставка), remove (удаление), classList (смена классов), textContent (текст), addEventListener (события), preventDefault (отмена отправки формы), localStorage (сохранение в браузере). В src/style.css показать Grid, Flexbox, переменные и @media.

## Локальная проверка

В Chromium на тестовой странице с непосредственной загрузкой файлов проверены 13 карточек и строк, три размера экрана, поиск, фильтры, модальное окно, сортировка, выделение строки, тема, валидация, добавление, удаление и восстановление. Ошибок Console/PageError не было. Из-за ограничения среды прямой HTTP-доступ не проверялся; localStorage имитировался. W3C, Lighthouse, HTTPS и остальные браузеры требуют проверки после публикации. Скриншоты docs сделаны в этом стенде.

# Wordly

Приложение для изучения языков (русский, английский, арабский, узбекский).
Created by Pahlavon Ashurov, Tashkent University of Humanities.

## Настройка Firebase (один раз)
1. Authentication → Settings → Authorized domains → Add domain: `ВАШ-НИК.github.io`.
2. Firestore Database → Rules → вставьте содержимое `firestore.rules` → Publish.
3. Authentication → Sign-in method → Email/Password должен быть включён.

## Публикация на GitHub Pages
1. Создайте репозиторий (например, `wordly`) и загрузите `index.html` и `firestore.rules`.
2. Settings → Pages → Branch: `main`, папка `/ (root)` → Save.
3. Сайт откроется по адресу `https://ВАШ-НИК.github.io/wordly/`.

## Как это работает
- Вход: никнейм и пароль (пароль от 6 символов). Внутри никнейм превращается в адрес вида `ник@wordly.app`, настоящая почта не нужна.
- Прогресс, классы, друзья, рейтинг и командная игра хранятся в Firestore.
- Забытый пароль восстановить нельзя, так как почты нет.
- Узбекский язык написан по новому алфавиту 2026 года (Ö, Ğ, Ş, Ç вместо Oʻ, Gʻ, Sh, Ch). Для озвучки и проверки произношения буквы автоматически переводятся в старое написание, потому что голосовые движки пока знают только его.


## Вход через Google
Firebase → Authentication → Sign-in method → Google → Enable.

Файл `*-firebase-adminsdk-*.json` — секретный ключ, не загружайте его в репозиторий.

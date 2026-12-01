# Публикация РЕКОТА
1. Распакуйте архив. Откройте папку recota в VS Code (в ней package.json).
2. Создайте пустой публичный репозиторий GitHub, например recota.
3. В Settings → Pages → Build and deployment → Source выберите GitHub Actions.
4. В терминале выполните команды (замените LOGIN и при необходимости имя репозитория):

```sh
git init
git add .
git commit -m "RECOTA demo"
git branch -M main
git remote add origin https://github.com/LOGIN/recota.git
git push -u origin main
```

5. Откройте Actions → Deploy RECOTA to GitHub Pages. После успешного запуска ссылка появится в Settings → Pages.
6. Для обновлений: git add .; git commit -m "Update site"; git push.

Сборка автоматически определяет имя репозитория. Все локальные изображения включены. Публичная версия — демонстрационная: форма не отправляет и не сохраняет данные, админ-панель отключена. Серверный код сохранён для локальной разработки. Не добавляйте реальные заявки, пароли или .env в публичный репозиторий. GitHub Pages не предназначен для постоянного коммерческого хостинга.

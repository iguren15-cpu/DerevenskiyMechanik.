СБОРКА APK БЕЗ КОМПЬЮТЕРА (через GitHub Actions)

Этот проект можно собрать в облаке GitHub с телефона.

1. Создайте аккаунт на https://github.com (если его ещё нет).
2. В браузере телефона откройте GitHub и создайте новый репозиторий:
   New repository -> имя DerevenskiyMechanik -> Public -> Create repository.
3. Откройте репозиторий -> Add file -> Upload files.
4. Загрузите содержимое этой папки с сохранением структуры каталогов.
   Важно: файл .github/workflows/android-apk.yml должен оказаться именно
   по пути .github/workflows/android-apk.yml в репозитории.
5. Нажмите Commit changes.
6. Откройте вкладку Actions. Выберите "Build Android APK".
7. Нажмите Run workflow и подтвердите Run workflow.
8. Дождитесь зелёной галочки (обычно несколько минут).
9. Откройте завершённый запуск workflow и внизу страницы скачайте артефакт
   DerevenskiyMechanik-APK. GitHub скачает ZIP с app-debug.apk внутри.
10. Распакуйте ZIP на телефоне и установите app-debug.apk.

Если мобильный браузер не даёт загрузить папку целиком, не пытайтесь
загружать ZIP проекта как один файл: GitHub Actions не распакует его
автоматически. Напишите мне, на каком шаге остановились — подскажу
вариант для телефона.

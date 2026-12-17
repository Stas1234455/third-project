# Продвинутый Git

Практическая работа № 14. Маракуца С. А., группа 301.

На странице показано, как проверить изменения в файле до и после `git add`. Нажмите «Показать команду для индекса», чтобы увидеть пример.

## Запуск

Откройте `index.html` в браузере. Для просмотра истории нужен Git.

```bash
git clone https://github.com/Stas1234455/third-project.git
cd third-project
git log --oneline
git diff HEAD~2 HEAD~1
```

**Технологии** — HTML, CSS и Git.

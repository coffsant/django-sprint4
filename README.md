# Блогикум

Финальный учебный проект Яндекс Практикума на Django. Пользователи могут
публиковать записи, добавлять к ним изображения и комментарии, управлять
своими профилями и модерировать собственный контент. Отложенные и снятые с
публикации записи видны автору, а посетителям доступны только опубликованные
материалы.

## Запуск

Требуется Python 3.12.

```bash
python -m venv venv
source venv/bin/activate  # Windows PowerShell: .\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd blogicum
python manage.py migrate
python manage.py loaddata ../db.json  # необязательно: загружает пример записей
python manage.py runserver
```

Проект откроется по адресу `http://127.0.0.1:8000/`. Письма для сброса пароля
сохраняются в `blogicum/sent_emails/`; эта директория исключена из Git.

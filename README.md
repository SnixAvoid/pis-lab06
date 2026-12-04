# Лабораторная работа №6

Добавил регистрацию на /register/ и вход на /login/. Проверил повторный логин, неверный пароль и успешный вход.

## Запуск

```
python -m pip install -r requirements.txt
cd blog
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

Откройте http://127.0.0.1:8000/.

# ПИС — ЛР №6

Джума Даниэль Анасович, БСТ2355.


Откройте /register/, введите имя и дважды пароль. После регистрации
выполните вход через /login/. Проверьте пустые поля, повторное имя и неверный
пароль. Вошедший пользователь может открыть форму публикации и выйти.

## Как запустить

Python 3.12 и Django 5.2. Создайте окружение: `python -m venv .venv`.
Активируйте его с помощью `.venv\Scripts\activate.bat` в cmd,
`.venv\Scripts\Activate.ps1` в PowerShell или `source .venv/bin/activate` в Linux.

```text
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Откройте http://127.0.0.1:8000/. Для входа в /admin/ создайте
суперпользователя командой `python manage.py createsuperuser`.
SQLite создаётся локально при миграции.

Для быстрого просмотра после миграций можно выполнить `python manage.py seed_demo`.
Команда создаёт три демонстрационные статьи без пароля и прав администратора у их автора.

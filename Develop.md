
### ディレクトリ構造
```
EmoCare/
├── backend/  # Django REST Framework
│   ├── manage.py
│   ├── db/  # SQLite database
│   │   └── db.sqlite3
│   ├── emo_core/  # Django App for both API and LINE Bot
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── line_bot_api.py  # LINE Bot logic here
│   └── config/  # Settings, WSGI, etc.
│       └── settings.py
├── frontend/  # JavaScript
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── main.js
└── README.md
```
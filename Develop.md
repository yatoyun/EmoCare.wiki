
### ディレクトリ構造
```
EmoCare/
├── backend/  # Django REST Framework
│   ├── manage.py
│   ├── db/  # SQLite database
│   │   └── db.sqlite3
│   ├── emo_core/  # Django App for API, LINE Bot, and Auth
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   ├── line_bot_api.py  # LINE Bot logic
│   │   └── auth/  # Authentication logic
│   │       ├── views_auth.py
│   │       └── serializers_auth.py
│   └── config/  # Settings, WSGI, etc.
│       └── settings.py
├── frontend/  # React
│   ├── package.json
│   ├── src/
│   │   ├── index.js
│   │   ├── App.js
│   │   ├── components/
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   └── EmoJournal.js
│   │   └── api/
│   │       └── api.js  # API calls here
│   └── public/
│       └── index.html
└── README.md

```
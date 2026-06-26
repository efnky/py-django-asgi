# py-django-asgi

Django served over **ASGI** (`proj/asgi.py` + `uvicorn`), via the committed
`Procfile`.

## Expected on deploy
**ASGI start should work.** `uvicorn proj.asgi:application` boots the Django ASGI
app. Should build and serve.

## Run
```bash
pip install -r requirements.txt
uvicorn proj.asgi:application --host 0.0.0.0 --port 8000
```

GLOSARIO IA - Python / Flask
1. Extrae el ZIP y abre la carpeta en Visual Studio Code.
2. Abre Terminal > Nueva terminal.
3. Ejecuta: python -m pip install -r requirements.txt
4. Ejecuta: python app.py
5. Abre http://127.0.0.1:5000 en tu navegador.
Para publicar: sube app.py y requirements.txt a un repositorio GitHub.
En Render crea un Web Service Python conectado al repositorio.
Build command: pip install -r requirements.txt
Start command: gunicorn app:app
Usa la URL publica que Render asigne. La URL local no funciona fuera de tu equipo.

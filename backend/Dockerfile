# TODO: imagen base de Python 3.11, variante slim
FROM python:3.11-slim

# TODO: directorio de trabajo /app
WORKDIR /app

# TODO: copiar requirements.txt
COPY requirements.txt .

# TODO: instalar dependencias sin caché
RUN pip install --no-cache-dir -r requirements.txt

# TODO: copiar el resto del código (app.py)
COPY app.py .

# TODO: variable para que los prints salgan sin buffer
ENV PYTHONUNBUFFERED=1

# TODO: documentar el puerto 5000
EXPOSE 5000

# TODO: comando de arranque con gunicorn
# Pista: gunicorn --bind 0.0.0.0:5000 --workers 2 app:app
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]

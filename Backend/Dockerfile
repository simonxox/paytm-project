FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

# DEV: run directly
CMD ["python3", "rds.py"]
# PROD alternative: use gunicorn if rds.py starts a Flask app:
# CMD ["gunicorn", "-b", "0.0.0.0:5000", "rds:app", "--workers", "2"]


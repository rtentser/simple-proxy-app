FROM python:3.10-slim

WORKDIR /app

COPY app.py .

RUN groupadd -r appuser && useradd -r -g appuser appuser

USER appuser

EXPOSE 8080

CMD ["python", "-u", "app.py"]
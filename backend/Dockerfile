FROM python:3.12-alpine

WORKDIR /app

RUN adduser -D appuser
USER appuser

COPY app.py .

EXPOSE 8080

CMD ["python", "app.py"]

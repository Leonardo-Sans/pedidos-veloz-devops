FROM python:3.11-alpine
WORKDIR /app
COPY . .
RUN adduser -D appuser
USER appuser
CMD ["python", "app.py"]

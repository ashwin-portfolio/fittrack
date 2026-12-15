FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Create non-root user and transfer ownership
RUN groupadd --system --gid 1001 appuser \
    && useradd --system --uid 1001 --gid 1001 --no-create-home appuser \
    && chown -R appuser:appuser /app

USER appuser

EXPOSE 8000

# For local docker runs (production runs on Vercel). PORT falls back to 8000.
CMD ["sh", "-c", "alembic upgrade head && python -m app.db.seeds && uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]

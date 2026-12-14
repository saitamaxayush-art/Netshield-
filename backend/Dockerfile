# NetShield API, run by Vercel as the "backend" service (see ../vercel.json).
# The root Dockerfile is the single-process alternative that also serves the frontend.
FROM python:3.14-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
# The code imports itself as "backend.*", so it goes in a folder of that name.
COPY . backend/
CMD ["sh", "-c", "exec python -m uvicorn backend.main:app --host 0.0.0.0 --port ${PORT:-80} --proxy-headers"]

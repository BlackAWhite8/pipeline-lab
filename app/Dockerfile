# ВНИМАНИЕ: базовый образ устарел специально — на занятии Trivy покажет,
# чем это грозит, и мы починим его вместе с преподавателем (занятие 1, шаг 4).
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
# Базовый образ приносит уязвимые копии, в том числе внутри ensurepip:
# setuptools 70.3.0 (CVE-2025-47273) → 78.1.1
# jaraco.context 5.3.0 (CVE-2026-23949) → 6.1.0
# wheel 0.45.1 (CVE-2026-24049) → 0.46.2
RUN pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir \
        "setuptools==78.1.1" \
        "jaraco.context==6.1.0" \
        "wheel==0.46.2" \
    && find /usr/local/lib -path '*/ensurepip/_bundled/*.whl' -delete

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]

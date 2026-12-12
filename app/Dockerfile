# ВНИМАНИЕ: базовый образ устарел специально — на занятии Trivy покажет,
# чем это грозит, и мы починим его вместе с преподавателем (занятие 1, шаг 4).
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
# Старые копии лежат в образе отдельно от pip: колеса ensurepip и
# setuptools/_vendor. setuptools 78.1.1 чинит CVE-2025-47273, но внутри
# него всё ещё jaraco.context 5.3.0. В 81.0.0 вендор уже 6.1.0.
# wheel 0.45.1 (CVE-2026-24049) → 0.46.2
RUN set -eux; \
    pip install --no-cache-dir -r requirements.txt; \
    rm -rf /usr/local/lib/python*/ensurepip/_bundled; \
    rm -rf /usr/local/lib/python*/site-packages/setuptools \
           /usr/local/lib/python*/site-packages/setuptools-*.dist-info \
           /usr/local/lib/python*/site-packages/pkg_resources \
           /usr/local/lib/python*/site-packages/_distutils_hack \
           /usr/local/lib/python*/site-packages/wheel \
           /usr/local/lib/python*/site-packages/wheel-*.dist-info \
           /usr/local/lib/python*/site-packages/jaraco \
           /usr/local/lib/python*/site-packages/jaraco*.dist-info; \
    pip install --no-cache-dir \
        "setuptools==81.0.0" \
        "jaraco.context==6.1.0" \
        "wheel==0.46.2"

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]

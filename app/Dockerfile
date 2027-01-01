FROM python:3.13.18-slim-trixie@sha256:8ecf205d1da0963036b80808e1d91b2a92c6eb305ecf9e663b5b4934e33d0f1f

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

# The base image lags behind Debian security fixes.
RUN apt-get update \
  && apt-get upgrade --yes \
  && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --no-compile -r requirements.txt \
  && pip uninstall --yes pip

COPY tracker tracker

USER 10001:10001
EXPOSE 8080
CMD ["uvicorn", "--factory", "tracker.main:create_app", "--host", "0.0.0.0", "--port", "8080", "--no-server-header"]

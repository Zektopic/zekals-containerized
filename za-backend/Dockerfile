FROM python:3.15-slim
RUN apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements*.txt ./
RUN pip install --no-cache-dir -r requirements-camera.txt && useradd --uid 10001 --create-home tracker
COPY --chown=tracker:tracker *.py ./
USER tracker
ENV PYTHONUNBUFFERED=1
EXPOSE 8765
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import os, socket; s = socket.create_connection(('127.0.0.1', int(os.environ.get('WEBSOCKET_PORT', '8765'))), timeout=2); s.close()"
CMD ["python", "eye_tracker.py"]

FROM python:3.14-slim

RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir Flask

COPY api.py /scripts/api.py

ENTRYPOINT ["python3", "-u", "/scripts/api.py"]

# CMD ["-v", "v3.0", "-l", "true"]

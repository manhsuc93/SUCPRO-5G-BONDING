FROM python:3.11-slim

WORKDIR /app

# FFmpeg receives SRT and relays it to configured RTMP/RTMPS destinations.
# Build the SRTLA receiver from the matching sender project's source.
RUN apt-get update && \
    apt-get install -y --no-install-recommends ffmpeg build-essential make util-linux && \
    rm -rf /var/lib/apt/lists/*

COPY srtla/ /tmp/srtla/
RUN make -C /tmp/srtla srtla_rec VERSION=SUCPRO && \
    install -m 0755 /tmp/srtla/srtla_rec /usr/local/bin/srtla_rec && \
    rm -rf /tmp/srtla

RUN useradd --system --no-create-home --shell /usr/sbin/nologin ratonet && \
    command -v setpriv

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN pip install --no-cache-dir -e .

EXPOSE 8000
EXPOSE 9000-9099/udp

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/api/status')" || exit 1

ENTRYPOINT ["sh", "/app/scripts/docker-entrypoint.sh"]
CMD ["python", "-m", "ratonet.server.main"]

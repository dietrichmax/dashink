FROM python:3.15.3-alpine@sha256:48c53a5a356e3f955049f568808a1497e3d2fed2db1f792b6525218e3bf7d8c7

# Lets Renovate find this project's releases: it resolves a Docker image to a
# source repo through this label, and without it a bump PR arrives with no
# release notes and nothing reports why. Must stay in the FINAL stage.
LABEL org.opencontainers.image.source="https://github.com/dietrichmax/dashink"

# DejaVu is the render font; Pillow needs a real TTF and the image ships none.
RUN apk add --no-cache font-dejavu
ENV DASHINK_FONT_DIR=/usr/share/fonts/dejavu

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
 && rm -rf /usr/local/lib/python*/site-packages/pip* \
           /usr/local/lib/python*/site-packages/setuptools* \
           /usr/local/lib/python*/site-packages/pkg_resources

COPY server/ ./

RUN addgroup -S dashink \
 && adduser -S -u 10001 -G dashink -h /home/dashink dashink \
 && chmod 700 /home/dashink
USER dashink

EXPOSE 8099

# One worker, two threads: renders are ~100ms and the only client is a Kindle
# waking up every few minutes. More workers would just duplicate the caches.
CMD ["gunicorn", "--bind", "0.0.0.0:8099", "--workers", "1", "--threads", "2", \
     "--access-logfile", "-", "app:app"]

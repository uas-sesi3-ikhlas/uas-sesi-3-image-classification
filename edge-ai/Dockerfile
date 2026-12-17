FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -r -u 10001 app
ENV DATA_DIR=/data
RUN mkdir -p /data && chown app /data
USER app
EXPOSE 5000
HEALTHCHECK --interval=15s --timeout=5s --start-period=20s CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"
CMD ["gunicorn","-w","2","-b","0.0.0.0:5000","--timeout","60","app:app"]

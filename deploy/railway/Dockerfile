# JalanPantau — image aplikasi untuk Railway (x86_64, CPU, tanpa GPU)
# =====================================================================
# Railway membangun image ini dari repo GitHub (branch scope-baru) lewat
# railway.json di root repo. Aplikasi tidak diubah perilakunya: tetap
# `python web/app.py`, hanya bind-nya mengikuti JP_HOST + PORT.
#
# Bobot model (app/weights/*.pt, *.onnx) TIDAK ada di git. Dua cara masuk:
#   1. WEIGHTS_BASE_URL (build arg / variabel Railway) menunjuk folder
#      publik berisi best.pt, best.onnx, scene_cls.pt -> diunduh saat build.
#   2. Tanpa variabel itu, image dibangun tanpa bobot dan deteksi gagal;
#      halaman tetap terbuka. Sengaja tidak error saat build supaya
#      penyebabnya terlihat jelas di log, bukan build merah misterius.
#
# Data awet: pasang Volume Railway di /app/web/instance (SQLite riwayat +
# thumbnail hasil). Tanpa volume, riwayat hilang setiap redeploy.
# =====================================================================

# ---------- Tahap 1: builder ----------
FROM python:3.11-slim-bookworm AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN apt-get update \
 && apt-get install -y --no-install-recommends build-essential \
 && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# torch CPU dulu dari index CPU, baru sisanya — urutan ini mencegah pip
# menarik wheel CUDA x86_64 yang beberapa GB dari PyPI.
COPY deploy/railway/requirements-railway.txt /tmp/requirements-railway.txt
RUN pip install --upgrade pip \
 && pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu \
 && pip install -r /tmp/requirements-railway.txt

# ---------- Tahap 2: runtime ----------
FROM python:3.11-slim-bookworm

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    TZ=Asia/Jakarta \
    JP_DEBUG=0 \
    JP_HOST=0.0.0.0 \
    JP_HTTPS=1 \
    JP_PRELOAD=0 \
    OMP_NUM_THREADS=2 \
    MKL_NUM_THREADS=2 \
    OPENBLAS_NUM_THREADS=2 \
    YOLO_AUTOINSTALL=false

# libglib2.0-0: opencv-headless; libgomp1: OpenMP torch/onnxruntime;
# curl: unduh bobot saat build; tzdata: Asia/Jakarta untuk log & sesi.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      libglib2.0-0 libgl1 libgomp1 tzdata curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/venv /opt/venv

WORKDIR /app
COPY . /app

# Unduh bobot bila WEIGHTS_BASE_URL diset (dan berkasnya belum ada dari
# konteks build, mis. deploy upload lokal yang menyertakan weights/).
ARG WEIGHTS_BASE_URL=""
RUN mkdir -p /app/web/instance/hasil /app/app/weights \
 && if [ -n "$WEIGHTS_BASE_URL" ]; then \
      for f in best.pt best.onnx scene_cls.pt; do \
        if [ ! -f "/app/app/weights/$f" ]; then \
          echo "Mengunduh bobot $f ..."; \
          curl -fL --retry 3 -o "/app/app/weights/$f" "$WEIGHTS_BASE_URL/$f"; \
        fi; \
      done; \
    fi \
 && ls -lh /app/app/weights/ || true

# Railway menyuntikkan PORT; 5000 hanya cadangan untuk jalan lokal.
EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=120s --retries=3 \
  CMD python -c "import os,urllib.request; urllib.request.urlopen('http://127.0.0.1:'+os.environ.get('PORT','5000')+'/', timeout=4)" || exit 1

CMD ["python", "web/app.py"]

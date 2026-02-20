# ===== Base Image (Python + slim for smaller size) =====
FROM python:3.11-slim

# Prevent python from buffering stdout/stderr
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

# Set working directory
WORKDIR /app

# ===== System Dependencies (FAISS + Torch + Transformers support) =====
RUN apt-get update && apt-get install -y \
    build-essential \
    gcc \
    g++ \
    git \
    curl \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libgl1 \
    && rm -rf /var/lib/apt/lists/*

# Upgrade pip (important for torch + transformers)
RUN pip install --upgrade pip

# ===== Install Python Dependencies (cached layer) =====
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

# ===== Copy Backend Source Code =====
COPY . .

# ===== Expose FastAPI Port =====
EXPOSE 8000

# ===== Production Start Command (BEST PRACTICE) =====
CMD ["uvicorn", "main_app:app", "--host", "0.0.0.0", "--port", "8000"]
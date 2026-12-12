# Use a lightweight Python base image to reduce container size and memory footprint
FROM python:3.11-slim

# Set environment variables to optimize performance and prevent out-of-memory errors on free tiers
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MALLOC_ARENA_MAX=2 \
    MPLBACKEND=Agg

# Set the working directory inside the container
WORKDIR /app

# Install essential build tools and PostgreSQL client libraries, then clean up apt cache
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements file and install Python dependencies without caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the entire project into the container
COPY . .

# Create required storage directories and collect static files for WhiteNoise
RUN mkdir -p media mlruns staticfiles && python manage.py collectstatic --noinput

# Expose the default application port
EXPOSE 8000

# Run database migrations and start Gunicorn with 1 worker and 2 threads to stay within 512MB RAM
CMD ["sh", "-c", "python manage.py migrate && gunicorn csv_analyzer.wsgi:application --bind 0.0.0.0:${PORT:-8000} --workers 1 --threads 2 --timeout 120"]

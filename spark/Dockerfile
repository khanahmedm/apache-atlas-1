FROM bitnami/spark:3.4.1

# Set environment variables
ENV PYSPARK_PYTHON=python3
ENV PYTHONIOENCODING=utf8
ENV DEBIAN_FRONTEND=noninteractive

# Install Python3 and necessary packages
USER root
RUN apt-get update && apt-get install -y \
    python3 python3-pip openjdk-17-jdk curl wget unzip nano vim && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Upgrade pip and install PySpark, Delta
RUN pip3 install --upgrade pip && \
    pip3 install pyspark==3.4.1 delta-spark==2.4.0

# Create shared workspace
RUN mkdir -p /shared && chmod -R 777 /shared

# Optional: Create a user to run spark non-root
RUN useradd -ms /bin/bash sparkuser && chown -R sparkuser:sparkuser /shared
USER sparkuser

WORKDIR /shared


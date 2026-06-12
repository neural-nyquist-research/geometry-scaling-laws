# Use Python 3.12.9 as the base
FROM python:3.12.9-slim

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

# Install system dependencies
RUN apt-get update && apt-get install -y \
    ffmpeg \
    unzip \
    build-essential \
    libsndfile1 \
    git \
	nano \
    && rm -rf /var/lib/apt/lists/*

# Create a non-root user for security
RUN useradd -m -s /bin/bash geometry_user

# Create the directory and set ownership BEFORE switching users
RUN mkdir -p /home/geometry_user/geometry && chown geometry_user:geometry_user /home/geometry_user/geometry

# Set the working directory
WORKDIR /home/geometry_user/geometry

# Now switch to the user
USER geometry_user

# Copy the scripts and requirements
COPY --chown=geometry_user:geometry_user environment_geometry_winpython3.12.9.0.txt ./

# Use --upgrade and --force-reinstall to ensure a clean slate
RUN python -m venv geometry_env && \
    ./geometry_env/bin/pip install --upgrade pip && \
    ./geometry_env/bin/pip install --no-cache-dir --force-reinstall -r environment_geometry_winpython3.12.9.0.txt

# Create necessary subdirectories for the data pipeline
RUN mkdir -p audios huggingface models inferred re-organized docs

# Copy the scripts and requirements
COPY --chown=geometry_user:geometry_user scripts.zip ./

# Unzip scripts and cleanup
RUN unzip -o scripts.zip && rm scripts.zip

# Entry point
CMD ["/bin/bash"]

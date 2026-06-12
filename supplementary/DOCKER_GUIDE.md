# Docker Deployment Guide

Follow these steps to containerize the Nyquist Analysis environment. This ensures all dependencies (FFmpeg, Python 3.12.9, and libraries) are perfectly configured.

## 1. Preparation (Build Context)
**CRITICAL:** Before running the build command, ensure your local directory contains the following files extracted from `supplementary.zip`. Docker requires these to be in the same folder as the `Dockerfile` to assemble the image:

*   `Dockerfile`
*   `environment_geometry_winpython3.12.9.0.txt`
*   `scripts.zip`

## 2. Build the Image
Open a terminal in that folder and run:
```bash
docker build -t geometry-analysis:latest .
```
*Docker will use the environment `.txt` file to build the virtual environments and bake the `scripts.zip` into the image.*

## 3. Prepare Host Storage
The experiment generates ~1TB of data. You must create these folders on your host machine **before** starting the container to avoid permission issues.

**Replace `/mnt/bigdrive/geometry_project/` with your actual path:**
```bash
export BASE_PATH="/mnt/bigdrive/geometry_project"
mkdir -p $BASE_PATH/{audios,huggingface,models,inferred,re-organized}
```

## 4. Run the Container
Launch the container using the command below. 

### ⚠️ IMPORTANT: Hardware Adaptation
The parameters `--memory=128g` and `--shm-size=16g` are tuned for high-performance research hardware. **You must adjust these to fit your machine's specifications:**

*   **Memory (`--memory`):** Set this to about 80% of your total physical RAM. 
    *   *Example (16GB RAM):* Use `--memory=12g`
    *   *Example (32GB RAM):* Use `--memory=26g`
*   **Shared Memory (`--shm-size`):** This is used for multiprocessing. 4g to 8g is usually sufficient for smaller builds.

Ensure the BASE_PATH variable is still set in your current session, or replace the variable in the command below with your full path.

```bash
docker run -it \
    --name geometry_instance \
    --memory=128g \
    --shm-size=16g \
    -v $BASE_PATH/audios:/home/geometry_user/geometry/audios \
    -v $BASE_PATH/huggingface:/home/geometry_user/geometry/huggingface \
    -v $BASE_PATH/models:/home/geometry_user/geometry/models \
    -v $BASE_PATH/inferred:/home/geometry_user/geometry/inferred \
    -v $BASE_PATH/re-organized:/home/geometry_user/geometry/re-organized \
    geometry-analysis:latest
```

**⚠️ Low-Memory Warning:** If your host machine has less than 128GB of RAM, you **must** also modify the `BATCH_LAYERS` or `BATCH_LAYERS_OVERRIDE` variables inside scripts `00_15_*.py` through `00_18_*.py`. If you don't, the Python process will be killed by the Linux OOM (Out Of Memory) killer despite the Docker settings.

## 5. Working Inside the Container
Once inside the bash prompt:

1. **Navigate to project root:** `cd ~/geometry` (Scripts are pre-extracted here).
2. **For all scripts:** 
   `source geometry_env/bin/activate`

## 6. Export/Transfer (Optional)
To move this environment to a different workstation:
```bash
# Save to file
docker save -o geometry_image_export.tar geometry-analysis:latest

# Load on new machine
docker load -i geometry_image_export.tar
```

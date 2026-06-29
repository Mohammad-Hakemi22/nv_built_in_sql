# Deploy Frigate (TensorRT / Nvidia GPU) on a Target PC

This guide walks you through deploying Frigate with Nvidia GPU support (RTX 3060/4060) on a remote PC using the source code from this project.

## Prerequisites (one-time setup on target PC)

### 1. Install Nvidia driver

```bash
sudo apt update
sudo apt install -y nvidia-driver-550
sudo reboot
```

After reboot, verify:

```bash
nvidia-smi
```

You should see your RTX 3060/4060 listed.

### 2. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in, or run: newgrp docker
```

### 3. Install Nvidia Container Toolkit

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -sL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update && sudo apt install -y nvidia-container-toolkit

sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Verify GPU access in Docker:

```bash
docker run --rm --gpus all nvidia/cuda:12.5.0-base-ubuntu22.04 nvidia-smi
```

---

## Step 1 — Copy the project to the target PC

From your development machine:

```bash
rsync -avz --progress /home/march/Projects/frigate-0.17.1/ user@target-pc:/home/$USER/frigate/
```

Replace `user@target-pc` with the target's SSH address.

---

## Step 2 — Build the TensorRT Docker image

SSH into the target PC and build:

```bash
cd ~/frigate/deploy
make build
```

This runs `make local-trt` at the project root, which uses `docker buildx bake` to build the `frigate-tensorrt` image. It compiles nginx from source, builds Python wheels, downloads CUDA 12.5 libraries, and assembles everything into `frigate:latest-tensorrt`.

**Build time:** ~20–30 minutes (mostly downloading CUDA packages and compiling nginx).

---

## Step 3 — Configure Frigate

Create your config directory and edit the config:

```bash
cd ~/frigate/deploy
mkdir -p config
cp config.yml.example config/config.yml
nano config/config.yml
```

At minimum, change:
- **Cameras** — replace `your_camera` with actual camera names and RTSP URLs
- **Storage path** — in `docker-compose.yml`, replace `/path/to/storage` with a real path (e.g., `~/frigate/media`)

Example camera block:

```yaml
cameras:
  driveway:
    enabled: true
    ffmpeg:
      inputs:
        - path: rtsp://user:pass@192.168.1.100:554/stream
          roles:
            - detect
            - record
    detect:
      width: 1280
      height: 720
    record:
      enabled: true
```

---

## Step 4 — Start Frigate

```bash
cd ~/frigate/deploy
make up
```

This builds the image (if not already built) and starts all services.

Verify it's running:

```bash
docker compose logs -f
```

The web UI will be available at `http://target-pc-ip:8971`.

---

## Management commands

| Command | Description |
|---------|-------------|
| `make build` | Build the Docker image only |
| `make up` | Build (if needed) and start all services |
| `make down` | Stop all services |
| `make logs` | Tail logs from all services |
| `make restart` | Restart all services |

---

## Auto-start on boot (systemd)

Create a systemd service to start Frigate automatically:

```bash
sudo tee /etc/systemd/system/frigate.service << 'EOF'
[Unit]
Description=Frigate NVR
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/$USER/frigate/deploy
ExecStart=/usr/bin/make up
ExecStop=/usr/bin/make down
StandardOutput=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frigate
```

---

## Updating

To update Frigate with the latest source code:

```bash
# On the target PC
cd ~/frigate

# Pull latest source
git pull

# Rebuild and restart
cd deploy
make restart
```

---

## Troubleshooting

**Web UI returns 403/500:**
The `web/dist/` directory is empty or the bind mount is wrong. Using `make local-trt` bakes the frontend into the image, so this shouldn't happen. If it does, check that the image was built successfully: `docker images frigate:latest-tensorrt`.

**GPU not detected:**
```bash
docker run --rm --gpus all nvidia/cuda:12.5.0-base-ubuntu22.04 nvidia-smi
```
If this fails, the Nvidia Container Toolkit is not installed correctly.

**Out of memory:**
Increase `shm_size` in `docker-compose.yml`. The default 512MB is fine for 2–4 cameras at 720p.

**Camera streams not connecting:**
Test the RTSP URL locally first: `ffplay rtsp://user:pass@camera_ip:554/stream`

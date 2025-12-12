### Step 1: Install ffmpeg

```bash
brew install ffmpeg
```

### Step 2: Install docker

```bash
brew install docker
```

### Step 3: Install docker-compose

```bash
brew install docker-compose
```

### Step 4: Connect USB camera to the machine

### Step 5: Check camera list

```bash
system_profiler SPCameraDataType
```

### Step 6: Check ffmpeg camera connection

```bash
ffmpeg -list_devices true -f avfoundation -i ""
```

Assuming the result is:

```bash
[0] Camera build-in
[1] Rapoo Camera
```

### Step 7: Start mediamtx docker container

Create directory `mediamtx_docker`

Docker compose file `docker-compose.yml`:

```yaml
services:
  mediamtx:
    image: bluenviron/mediamtx:latest
    container_name: mediamtx
    ports:
      - "${RTSP_PORT:-8554}:8554" # RTSP port
      - "${MEDIAMTX_API_PORT:-9997}:9997" # API port
    volumes:
      - ./mediamtx.yml:/mediamtx.yml:ro
    restart: unless-stopped
    network_mode: bridge # Use default bridge network
```

with yaml file `mediamtx.yml` in the `mediamtx_docker` directory

```yaml
api: yes
apiAddress: 0.0.0.0:9997

# RTSP configuration
rtspAddress: :8554
protocols: [tcp, udp]
encryption: "no"

# Authentication - DO NOT use this configuration when readUser and readPass are set
# authMethod: internal
# authInternalUsers:
#   - user: admin
#     pass: admin123

# Path configuration
paths:
  all:
    # Allow publishing from localhost (this script)
    publishUser: ""
    publishPass: ""
    publishIPs: ["127.0.0.1", "172.0.0.0/8", "192.168.0.0/16"]

    # Require authentication for reading/viewing
    readUser: admin
    readPass: admin123
```

Then run the command `docker compose -f mediamtx_docker/docker-compose.yml up -d` to start the mediamtx container

### Step 8: Run camera streaming script

```bash
ffmpeg -f avfoundation \
-framerate 30 \
-video_size 1280x720 \
-pixel_format uyvy422 \
-i "Rapoo Camera" \
-c:v hevc_videotoolbox \
-b:v 2M \
-realtime true \
-f rtsp \
-rtsp_transport tcp \
rtsp://admin:admin123@localhost:8554/mystream
```

Where the parameters are:

- `-f avfoundation`: use AVFoundation camera
- `-framerate 30`: frame rate 30fps
- `-video_size 1280x720`: video size 1280x720
- `-pixel_format uyvy422`: pixel format uyvy422
- `-i "Rapoo Camera"`: camera name or camera index like "1" or "2"
- `-c:v hevc_videotoolbox`: video codec hevc_videotoolbox for best quality
- `-b:v 2M`: bitrate 2M
- `-realtime true`: run in realtime
- `-f rtsp`: rtsp format
- `-rtsp_transport tcp`: tcp transport
- `rtsp://admin:admin123@localhost:8554/mystream`: rtsp url
- `admin:admin123`: username and password to connect to mediamtx
- `localhost:8554`: mediamtx port
- `mystream`: stream name

### Step 9: Check camera stream

```bash
ffplay -rtsp_transport tcp \
rtsp://admin:admin123@localhost:8554/mystream
```

### Bước 1: Cài ffmpeg

```bash
brew install ffmpeg
```

### Bước 2: Cài đặt docker

```bash
brew install docker
```

### Bước 3: Cài đặt docker-compose

```bash
brew install docker-compose
```

### Bước 4: Kết nối camera USB vào máy

### Bước 5: Kiểm tra danh sách camera

```bash
system_profiler SPCameraDataType
```

### Bước 6: Kiểm tra ffmeg kết nối camera

```bash
ffmpeg -list_devices true -f avfoundation -i ""
```

Giả sử kết quả là:

```bash
[0] Camera build-in
[1] Rapoo Camera
```

### Bước 7: Khởi chạy docker container mediamtx

Tạo thư mục `mediamtx_docker`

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
    network_mode: bridge # Sử dụng default bridge network
```

với file yaml `mediamtx.yml` trong thư mục `mediamtx_docker`

```yaml
api: yes
apiAddress: 0.0.0.0:9997

# RTSP configuration
rtspAddress: :8554
protocols: [tcp, udp]
encryption: "no"

# Authentication Tuyệt đối không dùng cấu hình này khi có readUser và readPass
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

Sau đó chạy lệnh `docker compose -f mediamtx_docker/docker-compose.yml up -d` để khởi chạy container mediamtx

### Bước 8: Chạy script stream camera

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

Trong đó các tham số là:

- `-f avfoundation`: sử dụng camera AVFoundation
- `-framerate 30`: tốc độ khung hình 30fps
- `-video_size 1280x720`: kích thước video 1280x720
- `-pixel_format uyvy422`: định dạng pixel uyvy422
- `-i "Rapoo Camera"`: tên camera hoặc index camera như "1" hay "2"
- `-c:v hevc_videotoolbox`: codec video hevc_videotoolbox để đảm bảo chất lượng tốt nhất
- `-b:v 2M`: tốc độ bit 2M
- `-realtime true`: chạy realtime
- `-f rtsp`: định dạng rtsp
- `-rtsp_transport tcp`: transport tcp
- `rtsp://admin:admin123@localhost:8554/mystream`: url rtsp
- `admin:admin123`: username và password để kết nối đến mediamtx
- `localhost:8554`: port mediamtx
- `mystream`: tên stream

### Bước 9: Kiểm tra stream camera

```bash
ffplay -rtsp_transport tcp \
rtsp://admin:admin123@localhost:8554/mystream
```

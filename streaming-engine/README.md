# Streaming Engine

Motor de streaming RTMP para StreamFlow

## Componentes

- **RTMP Server** - nginx-rtmp
- **FFmpeg** - Encoding e transcoding
- **WebRTC** - Preview em tempo real

## Setup

```bash
# Docker
docker run -d -p 1935:1935 tiangolo/nginx-rtmp

# Local
brew install nginx-rtmp-module
```

## Uso

### Push RTMP

```bash
ffmpeg -f dshow -i audio="Microphone" -f gdigrab -i desktop \
  -c:v libx264 -preset ultrafast -c:a aac \
  -f flv rtmp://localhost:1935/live/stream_key
```

### Pull RTMP

```bash
ffplay rtmp://localhost:1935/live/stream_key
```

## Documentação

- [Arquitetura](../docs/ARCHITECTURE.md)

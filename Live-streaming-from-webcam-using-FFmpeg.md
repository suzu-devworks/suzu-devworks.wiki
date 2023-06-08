# Live streaming from webcam using FFmpeg

FFmpeg で Web カメラをライブ配信します。

事の発端は、pythonでカメラ入力してhttpで配信するプログラムを作ろうかなと思ったら、Docker Desktop for Mac では USB のパススルーはできないってこと。

で、なんとかコンテナ内でカメラ使えないかと調べていたら、[ffmpeg](https://www.ffmpeg.org/ffmpeg-protocols.html) で P2P 出力できるらしい。

## Environment

- macOS 13.4
- ffmpeg 6.0 (Homebrew)
- vlc 3.0.18 (Homebrew)

## 情報の収集

**AVFoundation video devices:**

```shell
ffmpeg -hide_banner -list_devices true -f avfoundation -i ""
```

**Supported modes:**

```shell
ffmpeg -hide_banner -f avfoundation -i "0"
```


## UDP (unicast)

_Client_:

- vlc: udp://@127.0.0.1:1234

TODO ffplay not work?

_Server_:

```shell
ffmpeg -hide_banner -re -f avfoundation -r 30 -pix_fmt:v yuyv422 -s:v 640x480 -i "0" \
    -c:v h264_videotoolbox -tag avc1 -b:v 500k -an -f mpegts "udp://127.0.0.1:1234?pkt_size=1316"
```

besides this:

```shell
 ffmpeg -hide_banner -re -stream_loop -1 -i input.mp4 \
    -c:v copy -an -f mpegts "udp://127.0.0.1:1234?pkt_size=1316"
```

## UDP (murticast)

**マルチキャストアドレスは firewall で塞がっているので注意**

_Client_:

- vlc : udp://@:1234

TODO ffplay not work?

_Server_:

```shell
ffmpeg -hide_banner -re -f avfoundation -framerate 30 -pix_fmt yuyv422 -s:v 640x480 -i "0" \
    -c:v h264_videotoolbox -tag avc1 -b:v 5000k -f mpegts "udp://224.0.0.1:1234?pkt_size=1316"
```

## TCP

TODO

## HTTP

_Client?_:

```shell
ffplay -hide_banner -listen 1 -i http://127.0.0.1:8234
```

_Server?_:

```shell
ffmpeg -hide_banner -re -f avfoundation -framerate 30 -pix_fmt yuyv422 -s:v 640x480 -i "0" \
    -c:v h264_videotoolbox -tag avc1 -b:v 5000k -f mpegts http://127.0.0.1:8234
```


## SRT

_Client?_:

```shell
ffplay -i "srt://127.0.0.1:1234?mode=listener"
```

_Server?_:

```shell
ffmpeg -hide_banner -re -f avfoundation -framerate 30 -pix_fmt yuyv422 -s:v 640x480 -i "0" \
    -c:v h264_videotoolbox -tag avc1 -b:v 5000k -listen 1 -f mpegts srt://127.0.0.1:1234
```

## RTMP

_Server_:

```shell
docker run --rm -p 1935:1935 tiangolo/nginx-rtmp
```
_First Mile_:

```shell
ffmpeg -hide_banner -re -f avfoundation -framerate 30 -pix_fmt yuyv422 -s:v 640x480 -i "0" \
  -c:v h264_videotoolbox -b:v 5000k -an -f flv "rtmp://127.0.0.1:1935/live"
```

_Last Mile_:

```shell
ffplay -rtmp_buffer 36000000 -i "rtmp://127.0.0.1:1935/live"
```

## RTSP/RTP

TODO

## HLS

TODO



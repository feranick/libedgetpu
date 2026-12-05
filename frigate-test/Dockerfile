FROM ghcr.io/blakeblackshear/frigate:55ef0b3

COPY libedgetpu1-max_16.0tf2.19.1-1+coral1_amd64.deb /tmp/libedgetpu.deb

RUN apt-get update \
    && apt-get install -y /tmp/libedgetpu.deb \
    && rm -f /tmp/libedgetpu.deb \
    && rm -rf /var/lib/apt/lists/

FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS builder

RUN apk add --no-cache aom-dev bash binutils build-base bzip2-dev ca-certificates curl dav1d-dev fontconfig-dev freetype-dev fribidi-dev gnutls-dev harfbuzz-dev lame-dev libass-dev libtheora-dev libvorbis-dev libvpx-dev libwebp-dev libxml2-dev linux-headers openjpeg-dev opus-dev perl pkgconf soxr-dev speex-dev svt-av1-dev x264-dev x265-dev xz xz-dev zimg-dev zlib-dev lksctp-tools-dev

WORKDIR /build

RUN curl -fsSL --retry 3 https://deb.debian.org/debian/pool/main/f/ffmpeg/ffmpeg_9.1.orig.tar.xz -o ffmpeg.tar.xz \
    && echo "1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433  ffmpeg.tar.xz" | sha256sum -c - \
    && mkdir ffmpeg \
    && tar -xJf ffmpeg.tar.xz -C ffmpeg --strip-components=1

WORKDIR /build/ffmpeg

RUN ./configure --prefix=/usr --libdir=/usr/lib --arch=aarch64 --enable-shared --disable-static --enable-pic --enable-gpl --enable-gnutls --enable-libx264 --enable-libx265 --enable-libvpx --enable-libaom --enable-libdav1d --enable-libsvtav1 --enable-libopus --enable-libmp3lame --enable-libvorbis --enable-libwebp --enable-libass --enable-libfreetype --enable-libfontconfig --enable-libfribidi --enable-libharfbuzz --enable-libsoxr --enable-libspeex --enable-libtheora --enable-libopenjpeg --enable-libzimg --enable-libxml2 --enable-zlib --enable-bzlib --enable-lzma --disable-ffplay --disable-doc --disable-debug --disable-autodetect --enable-protocol=sctp


RUN grep -Eq '^#define CONFIG_SCTP_PROTOCOL 1$' config_components.h \
    && echo SCTP_PROTOCOL_CONFIGURATION_PASS=1

FROM builder AS compiler

RUN make -j4 \
    && make install DESTDIR=/stage

RUN mkdir -p /artifact \
    && apk info -v > /artifact/BUILD_PACKAGES.txt \
    && cp ffbuild/config.mak /artifact/CONFIGURATION.txt \
    && cp config.h /artifact/CONFIG_HEADER.txt \
    && tar -czf /artifact/ffmpeg-9.1-arm64-musl.tar.gz -C /stage . \
    && cd /artifact \
    && sha256sum BUILD_PACKAGES.txt CONFIGURATION.txt CONFIG_HEADER.txt ffmpeg-9.1-arm64-musl.tar.gz > SHA256SUMS

FROM scratch AS artifact

COPY --from=compiler /artifact/ /

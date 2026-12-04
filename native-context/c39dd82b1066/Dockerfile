# syntax=docker/dockerfile:1
FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS builder

RUN apk add --no-cache \
    build-base linux-headers \
    autoconf automake libtool pkgconf \
    curl ca-certificates patch xz binutils \
    glib-dev cairo-dev sqlite-dev \
    libxml2-dev openjpeg-dev tiff-dev \
    libpng-dev gdk-pixbuf-dev \
    libjpeg-turbo-dev zlib-dev

WORKDIR /build

RUN curl -fsSL 'https://deb.debian.org/debian/pool/main/o/openslide/openslide_3.4.1+dfsg.orig.tar.xz' -o upstream.tar \
    && echo '0257266cc2d2dab4da3c82f0d090b78dda8a1ed9d925d9ae7fee26a2d72b6058  upstream.tar' | sha256sum -c - \
    && mkdir openslide \
    && tar -xf upstream.tar -C openslide --strip-components=1

WORKDIR /build/openslide

RUN curl -fsSL 'https://deb.debian.org/debian/pool/main/o/openslide/openslide_3.4.1+dfsg-7+deb13u1.debian.tar.xz' -o debian.tar \
    && echo 'b9fade4b8151c74315ab72ece5b13fefae39dafc7e6c51c58ebf1f1aa5c8aad2  debian.tar' | sha256sum -c - \
    && tar -xf debian.tar

RUN set -eu; \
    if [ -f debian/patches/series ]; then \
        while read -r patchname options; do \
            case "$patchname" in ""|\#*) continue ;; esac; \
            patch --batch --forward ${options:--p1} < "debian/patches/$patchname"; \
            echo "DEBIAN_PATCH_APPLIED=$patchname"; \
        done < debian/patches/series; \
    fi

RUN autoreconf -fi \
    && ./configure \
        --prefix=/usr \
        --libdir=/usr/lib \
        --enable-shared \
        --disable-static

FROM builder AS compiler

RUN make -j 4 \
    && make DESTDIR=/stage install

RUN test -e /stage/usr/lib/libopenslide.so \
    && test -f /stage/usr/lib/pkgconfig/openslide.pc \
    && mkdir -p /out \
    && tar -czf /out/openslide-3.4.1-arm64-musl.tar.gz -C /stage . \
    && apk info -v > /out/BUILD_PACKAGES.txt \
    && cp config.log /out/CONFIGURATION.txt \
    && if [ -f debian/patches/series ]; then \
        cp debian/patches/series /out/DEBIAN_PATCHES.txt; \
    else \
        touch /out/DEBIAN_PATCHES.txt; \
    fi \
    && cd /out \
    && sha256sum * > SHA256SUMS

FROM scratch AS artifact
COPY --from=compiler /out/ /

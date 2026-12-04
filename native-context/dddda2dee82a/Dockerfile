# syntax=docker/dockerfile:1
FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS builder
RUN apk add --no-cache build-base linux-headers meson ninja pkgconf curl ca-certificates binutils python3 glib-dev expat-dev libjpeg-turbo-dev libpng-dev tiff-dev libwebp-dev lcms2-dev libexif-dev libxml2-dev librsvg-dev cairo-dev pango-dev fontconfig-dev freetype-dev harfbuzz-dev giflib-dev libheif-dev openjpeg-dev fftw-dev cfitsio-dev libarchive-dev imath-dev libdeflate-dev libdeflate-static zlib-dev aom-dev dav1d-dev rav1e-dev svt-av1-dev libyuv libyuv-dev
RUN apk add --no-cache pc:libhwy pc:libjxl pc:libjxl_threads pc:imagequant pc:poppler-glib   pc:cgif pc:MagickCore
WORKDIR /build
COPY native-assets/48ebf42bfb09338c5de94af782c858dc64a0998e269564513d00a2b9aceaa3fc.tar.gz /tmp/dependency-0.tar.gz
RUN echo '48ebf42bfb09338c5de94af782c858dc64a0998e269564513d00a2b9aceaa3fc  /tmp/dependency-0.tar.gz' | sha256sum -c - && tar -xzf /tmp/dependency-0.tar.gz -C / && rm /tmp/dependency-0.tar.gz
COPY native-assets/aeb6ed170efbcc56ae80691fad593fe72aadfed416dab0153fd04859429e7ea1.tar.gz /tmp/dependency-1.tar.gz
RUN echo 'aeb6ed170efbcc56ae80691fad593fe72aadfed416dab0153fd04859429e7ea1  /tmp/dependency-1.tar.gz' | sha256sum -c - && tar -xzf /tmp/dependency-1.tar.gz -C / && rm /tmp/dependency-1.tar.gz
RUN curl -fsSL --retry 3 https://deb.debian.org/debian/pool/main/v/vips/vips_8.18.8.orig.tar.gz -o source.tar.gz && echo 'd76c94c89b4b581e0521e03f3a95ebf97c73d1a122689dfe2c83119849086b2e  source.tar.gz' | sha256sum -c - && mkdir source && tar -xzf source.tar.gz -C source --strip-components=1

RUN pkg-config --modversion OpenEXR libavif libgav1

RUN apk add --no-cache \
    libaec-dev curl-dev openssl-dev \
    gdk-pixbuf-dev sqlite-dev \
    "so:librav1e.so.0.8"

COPY native-assets/18fdc49def9fcdff5748919d234e5939e6403e32480268d4487feea49b0bc725.tar.gz /tmp/hdf5-matio.tar.gz

RUN echo '18fdc49def9fcdff5748919d234e5939e6403e32480268d4487feea49b0bc725  /tmp/hdf5-matio.tar.gz' | sha256sum -c - \
    && tar -xzf /tmp/hdf5-matio.tar.gz -C / \
    && rm /tmp/hdf5-matio.tar.gz

COPY native-assets/7566c608448ed0d730cd1f6320e1f66789db4cacbf693a3a49b95ed9a757876d.tar.gz /tmp/openslide.tar.gz

RUN echo '7566c608448ed0d730cd1f6320e1f66789db4cacbf693a3a49b95ed9a757876d  /tmp/openslide.tar.gz' | sha256sum -c - \
    && tar -xzf /tmp/openslide.tar.gz -C / \
    && rm /tmp/openslide.tar.gz

COPY native-assets/4e8b7f9c8ecb5ddde5fb249019bb61b953c086874ba9e977af8baad013088321.tar.gz /tmp/libavif-gainmap.tar.gz

RUN echo '4e8b7f9c8ecb5ddde5fb249019bb61b953c086874ba9e977af8baad013088321  /tmp/libavif-gainmap.tar.gz' | sha256sum -c - \
    && tar -xzf /tmp/libavif-gainmap.tar.gz -C / \
    && rm /tmp/libavif-gainmap.tar.gz

RUN set -eu; \
    test "$(pkg-config --modversion matio)" = "1.5.28"; \
    test "$(pkg-config --modversion openslide)" = "3.4.1"; \
    test "$(pkg-config --modversion libavif)" = "1.4.2"; \
    test "$(pkg-config --modversion OpenEXR)" = "3.4.16"; \
    echo NATIVE_DEPENDENCIES_READY=1

RUN meson setup build source \
    --prefix=/usr \
    --libdir=lib \
    --buildtype=release \
    --wrap-mode=nofallback \
    -Ddefault_library=shared \
    -Darchive=enabled \
    -Dcfitsio=enabled \
    -Dcgif=enabled \
    -Dexif=enabled \
    -Dfftw=enabled \
    -Dfontconfig=enabled \
    -Dheif=enabled \
    -Dheif-module=enabled \
    -Dhighway=enabled \
    -Dimagequant=enabled \
    -Djpeg=enabled \
    -Djpeg-xl=enabled \
    -Djpeg-xl-module=enabled \
    -Dlcms=enabled \
    -Dmagick=enabled \
    -Dmagick-module=enabled \
    -Dmatio=enabled \
    -Dmodules=enabled \
    -Dopenexr=enabled \
    -Dopenjpeg=enabled \
    -Dopenslide=enabled \
    -Dopenslide-module=enabled \
    -Dpangocairo=enabled \
    -Dpng=enabled \
    -Dpoppler=enabled \
    -Dpoppler-module=enabled \
    -Drsvg=enabled \
    -Dtiff=enabled \
    -Dwebp=enabled \
    -Dzlib=enabled \
    -Duhdr=disabled \
    -Dnifti=disabled \
    -Draw=disabled \
    -Dorc=disabled \
    -Dpdfium=disabled \
    -Dquantizr=disabled \
    -Dspng=disabled \
    -Dmagick-package=MagickCore \
    -Dcplusplus=true \
    -Ddeprecated=true \
    -Dradiance=true \
    -Danalyze=true \
    -Dppm=true \
    -Dnsgif=true

RUN meson configure build

FROM builder AS compiler

RUN meson compile -C build -j 4

RUN DESTDIR=/stage meson install -C build --no-rebuild

RUN mkdir -p /out \
    && tar -czf /out/vips-8.18.8-arm64-musl.tar.gz -C /stage . \
    && apk info -v > /out/BUILD_PACKAGES.txt \
    && meson configure build > /out/MESON_CONFIGURATION.txt \
    && cp build/meson-info/intro-buildoptions.json /out/BUILD_OPTIONS.json \
    && cp build/meson-info/intro-dependencies.json /out/DEPENDENCIES.json \
    && cd /out \
    && sha256sum * > SHA256SUMS

FROM scratch AS artifact
COPY --from=compiler /out/ /

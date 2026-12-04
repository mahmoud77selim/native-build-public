# syntax=docker/dockerfile:1
FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS builder

RUN apk add --no-cache \
    build-base linux-headers cmake ninja \
    autoconf automake libtool pkgconf \
    curl curl-dev ca-certificates openssl-dev \
    zlib-dev libaec-dev binutils

WORKDIR /build

RUN curl -fsSL 'https://codeload.github.com/HDFGroup/hdf5/tar.gz/refs/tags/hdf5_1.14.5' -o hdf5.tar.gz \
    && echo 'c83996dc79080a34e7b5244a1d5ea076abfd642ec12d7c25388e2fdd81d26350  hdf5.tar.gz' | sha256sum -c - \
    && mkdir hdf5 \
    && tar -xzf hdf5.tar.gz -C hdf5 --strip-components=1

RUN curl -fsSL 'https://codeload.github.com/tbeu/matio/tar.gz/refs/tags/v1.5.28' -o matio.tar.gz \
    && echo '04d14160a637ea822593c336b231227372179f650250c98024a8a2b744afef25  matio.tar.gz' | sha256sum -c - \
    && mkdir matio \
    && tar -xzf matio.tar.gz -C matio --strip-components=1

COPY <<'EOF' /build/hdf5/FindSZIP.cmake
find_package(libaec CONFIG REQUIRED
    PATHS /usr/lib/cmake/libaec
    NO_DEFAULT_PATH
)

if(NOT TARGET libaec::sz-shared)
    message(FATAL_ERROR "Native SZIP imported target missing")
endif()

set(SZIP_LIBRARIES libaec::sz-shared)

get_target_property(
    SZIP_INCLUDE_DIR
    libaec::sz-shared
    INTERFACE_INCLUDE_DIRECTORIES
)

include(FindPackageHandleStandardArgs)

find_package_handle_standard_args(
    SZIP
    REQUIRED_VARS SZIP_INCLUDE_DIR SZIP_LIBRARIES
)

message(STATUS "SZIP imported target: ${SZIP_LIBRARIES}")
EOF

RUN test -f /usr/include/szlib.h \
    && test -f /usr/lib/libsz.so

RUN cmake -S hdf5 -B hdf5-build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DBUILD_SHARED_LIBS=ON \
    -DBUILD_TESTING=OFF \
    -DHDF5_BUILD_EXAMPLES=OFF \
    -DHDF5_BUILD_TOOLS=ON \
    -DHDF5_BUILD_HL_LIB=ON \
    -DHDF5_BUILD_CPP_LIB=OFF \
    -DHDF5_BUILD_FORTRAN=OFF \
    -DHDF5_ENABLE_Z_LIB_SUPPORT=ON \
    -DCMAKE_MODULE_PATH=/build/hdf5 \
    -DHDF5_USE_LIBAEC_STATIC=OFF \
    -DHDF5_ENABLE_SZIP_SUPPORT=ON \
    -DHDF5_ENABLE_SZIP_ENCODING=ON \
    -DHDF5_ENABLE_ROS3_VFD=ON

RUN set -eu; \
    grep -q '^HDF5_ENABLE_SZIP_SUPPORT:BOOL=ON$' /build/hdf5-build/CMakeCache.txt; \
    grep -q '^HDF5_ENABLE_SZIP_ENCODING:BOOL=ON$' /build/hdf5-build/CMakeCache.txt; \
    header="$(find /build/hdf5-build -type f -name H5pubconf.h -print -quit)"; \
    test -n "$header"; \
    grep -E '^#define[[:space:]]+H5_HAVE_FILTER_SZIP[[:space:]]+1' "$header"; \
    echo SZIP_FEATURE_GATE_PASS=1

FROM builder AS compiler

RUN cmake --build hdf5-build -j 4 \
    && DESTDIR=/stage cmake --install hdf5-build \
    && cp -a /stage/usr/. /usr/

RUN readelf -d /usr/lib/libhdf5.so | grep -q 'libsz.so'

WORKDIR /build/matio

RUN autoreconf -fi \
    && ./configure \
        --prefix=/usr \
        --libdir=/usr/lib \
        --enable-shared \
        --disable-static \
        --with-hdf5=/usr \
        --with-zlib=/usr

RUN make -j 4 \
    && make DESTDIR=/stage install

RUN mkdir -p /out \
    && tar -czf /out/hdf5-matio-arm64-musl.tar.gz -C /stage . \
    && apk info -v > /out/BUILD_PACKAGES.txt \
    && cp /build/hdf5-build/CMakeCache.txt /out/HDF5_CMAKE_CACHE.txt \
    && cp /build/matio/config.log /out/MATIO_CONFIG.txt \
    && cd /out \
    && sha256sum * > SHA256SUMS

FROM scratch AS artifact
COPY --from=compiler /out/ /

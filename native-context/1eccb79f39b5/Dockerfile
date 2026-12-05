# syntax=docker/dockerfile:1
FROM python@sha256:9ef1a599f863231c3d91e941389bfdc4a2d6070557243d54df1a4e57015b960e AS build

RUN apk add --no-cache \
    build-base=0.5-r4 \
    binutils \
    curl \
    ca-certificates

RUN python -c "import sys,platform,sysconfig; assert sys.version_info[:2]==(3,13); assert platform.machine()=='aarch64'; assert 'musl' in sysconfig.get_config_var('SOABI')"

COPY native-assets/eabe2c8caca8a9ce5112eb000827ff346bd8bb0b4964f1bb69e9dd37513cd7da.tar.gz /tmp/ffi-native.tar.gz

RUN mkdir -p /native/lib /src /out /stage/tvm_ffi/lib && \
    echo 'eabe2c8caca8a9ce5112eb000827ff346bd8bb0b4964f1bb69e9dd37513cd7da  /tmp/ffi-native.tar.gz' | sha256sum -c - && \
    tar -xzf /tmp/ffi-native.tar.gz -C /native/lib && \
    echo '183e27ba72cd3db3f0c7cf9954fe5b8e86ce2425cb69a81ca7219923591415b6  /native/lib/libtvm_ffi.so' | sha256sum -c -

RUN curl -fL --retry 2 \
    'https://files.pythonhosted.org/packages/12/68/94f5f874812c23d972ea2d62f3d2754ddb3a38dd010434653db3cfe77ae8/apache_tvm_ffi-0.1.14.post0.tar.gz' \
    -o /tmp/ffi-source.tar.gz && \
    echo '53cb68ac05ca84fd32042211c13fcee372729dcbff537f8689289b7f2f7d765d  /tmp/ffi-source.tar.gz' | sha256sum -c - && \
    tar -xzf /tmp/ffi-source.tar.gz --strip-components=1 -C /src

RUN curl -fL --retry 2 \
    'https://files.pythonhosted.org/packages/4d/70/d59fa4261f5ce586f43d8716de1da33d813afc116f0bf9173bf4cdbfdb2a/ninja-1.13.2-py3-none-musllinux_1_2_aarch64.whl' \
    -o /tmp/ninja-1.13.2-py3-none-musllinux_1_2_aarch64.whl && \
    echo '0e083700470c02ca154a855ae6d692d03564f5064cae52e113896f9ccc078418  /tmp/ninja-1.13.2-py3-none-musllinux_1_2_aarch64.whl' | sha256sum -c -

RUN python -m pip install --no-cache-dir --only-binary=:all: \
    Cython==3.3.2 \
    typing-extensions==4.16.0

WORKDIR /src

RUN test -f python/tvm_ffi/cython/core.pyx && \
    test -f src/ffi/testing/testing.cc && \
    test -f include/tvm/ffi/c_api.h && \
    test -f 3rdparty/dlpack/include/dlpack/dlpack.h && \
    test -f python/tvm_ffi/_version.py

RUN python -m cython --cplus \
    python/tvm_ffi/cython/core.pyx \
    -o /tmp/core.cpp \
    --module-name tvm_ffi.core

RUN cp -a python/tvm_ffi/. /stage/tvm_ffi/ && \
    cp /native/lib/libtvm_ffi.so /stage/tvm_ffi/lib/


# SRVNX_FFI_ENDIAN_REGRESSION_GATE
RUN python -c "import sys,platform; assert sys.byteorder=='little'; assert platform.machine()=='aarch64'" && \
    printf '%s\n' \
        '#if __BYTE_ORDER__ != __ORDER_LITTLE_ENDIAN__' \
        '#error Unexpected target byte order' \
        '#endif' \
        '#include <tvm/ffi/endian.h>' \
        '#if TVM_FFI_LITTLE_ENDIAN != 1' \
        '#error Invalid FFI byte order definition' \
        '#endif' \
        > /tmp/ffi-endian-regression.cc && \
    g++ -std=c++17 \
        -DTVM_FFI_CMAKE_LITTLE_ENDIAN=1 \
        -I/src/include \
        -I/src/3rdparty/dlpack/include \
        -fsyntax-only /tmp/ffi-endian-regression.cc && \
    rm /tmp/ffi-endian-regression.cc && \
    echo FFI_ENDIAN_REGRESSION_PASS=1

RUN g++ -std=c++17 -DTVM_FFI_CMAKE_LITTLE_ENDIAN=1 -O2 -fPIC -shared \
    -DTVM_FFI_DLL_EXPORT_INCLUDE_METADATA=1 \
    -I/src/include \
    -I/src/3rdparty/dlpack/include \
    /src/src/ffi/testing/testing.cc \
    -L/native/lib -ltvm_ffi \
    -Wl,-rpath,'$ORIGIN' \
    -o /stage/tvm_ffi/lib/libtvm_ffi_testing.so

RUN g++ -std=c++17 -DTVM_FFI_CMAKE_LITTLE_ENDIAN=1 -O2 -fPIC -shared \
    $(python3-config --includes) \
    -I/src/include \
    -I/src/3rdparty/dlpack/include \
    -I/src/python/tvm_ffi/cython \
    /tmp/core.cpp \
    -L/stage/tvm_ffi/lib \
    -ltvm_ffi -ltvm_ffi_testing \
    -Wl,-rpath,'$ORIGIN/lib' \
    -o "/stage/tvm_ffi/core$(python3-config --extension-suffix)"

RUN mkdir -p /stage/tvm_ffi/include && \
    cp -a /src/include/. /stage/tvm_ffi/include/ && \
    cp -a /src/3rdparty/dlpack/include/. /stage/tvm_ffi/include/ && \
    cp /src/python/tvm_ffi/cython/*.h /stage/tvm_ffi/include/

ENV PYTHONPATH=/stage
ENV LD_LIBRARY_PATH=/stage/tvm_ffi/lib

RUN python - <<'PYTEST'
import pathlib
import hashlib
import sys
import tvm_ffi
from tvm_ffi import core, libinfo

assert sys.version_info[:2] == (3, 13)

library = pathlib.Path(libinfo.find_libtvm_ffi())
assert hashlib.sha256(library.read_bytes()).hexdigest() == "183e27ba72cd3db3f0c7cf9954fe5b8e86ce2425cb69a81ca7219923591415b6"

assert "cpython-313" in core.__file__
assert "onnxruntime" not in sys.modules

paths = {
    line.split()[-1]
    for line in pathlib.Path("/proc/self/maps").read_text().splitlines()
    if "libtvm_ffi.so" in line
}

assert len(paths) == 1, paths

print("PYTHON_FFI_IMPORT_PASS=1")
print("ORIGINAL_FFI_LIBRARY_REUSED=1")
print("DUPLICATE_FFI_LIBRARY_COUNT=0")
PYTEST

RUN echo '183e27ba72cd3db3f0c7cf9954fe5b8e86ce2425cb69a81ca7219923591415b6  /stage/tvm_ffi/lib/libtvm_ffi.so' | sha256sum -c - && \
    rm /stage/tvm_ffi/lib/libtvm_ffi.so && \
    find /stage -type d -name __pycache__ -exec rm -rf {} + && \
    tar -czf /out/tvm-python-bridge-cp313-arm64-musl.tar.gz -C /stage . && \
    printf '%s\n' \
        'PYTHON_FFI_IMPORT_PASS=1' \
        'ORIGINAL_FFI_LIBRARY_REUSED=1' \
        'DUPLICATE_FFI_LIBRARY_COUNT=0' \
        'TVM_RECOMPILED=0' \
        'FULL_MODEL_EXECUTION_VERIFIED=0' \
        > /out/VALIDATION.txt && \
    printf '%s\n' '183e27ba72cd3db3f0c7cf9954fe5b8e86ce2425cb69a81ca7219923591415b6' > /out/REQUIRED_FFI_SHA256 && \
    cd /out && \
    sha256sum \
        tvm-python-bridge-cp313-arm64-musl.tar.gz \
        VALIDATION.txt REQUIRED_FFI_SHA256 \
        > SHA256SUMS

FROM scratch AS artifact
COPY --from=build /out/ /

# syntax=docker/dockerfile:1

FROM alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS build

RUN apk add --no-cache \
    ca-certificates \
    git \
    gcc=15.2.0-r5 \
    g++=15.2.0-r5 \
    build-base=0.5-r4 \
    llvm22-dev=22.1.3-r1 \
    clang22=22.1.3-r2 \
    lld22=22.1.3-r0 \
    cmake=4.2.3-r0 \
    samurai=1.2-r8 \
    z3-dev=4.16.0-r1 \
    linux-headers \
    python3 \
    binutils \
    libxml2-dev \
    zlib-dev \
    zstd-dev

WORKDIR /src

RUN git init tvm \
    && cd tvm \
    && git remote add origin https://github.com/apache/tvm.git \
    && git fetch --depth=1 origin 7b5acb32bd271342a24130f4ef439ff6c2e52c6c \
    && git checkout --detach FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "7b5acb32bd271342a24130f4ef439ff6c2e52c6c" \
    && git submodule update --init --recursive --depth=1 3rdparty/tvm-ffi \
    && test "$(git -C 3rdparty/tvm-ffi rev-parse HEAD)" = "daf594da8e6950fdc02ae35fcf4e0ab2e59a4979"

WORKDIR /src/tvm

RUN set -eu; \
    LLVM_CONFIG="$(find /usr -name 'llvm-config*' -type f | head -n 1)"; \
    test -n "$LLVM_CONFIG"; \
    test "$("$LLVM_CONFIG" --version)" = "22.1.3"; \
    test "$(uname -m)" = "aarch64"; \
    cmake -S . -B /build -G Ninja \
        -DCMAKE_MAKE_PROGRAM=/usr/bin/samu \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_COMPILER=/usr/bin/gcc \
        -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
        -DCMAKE_INSTALL_PREFIX=/opt/tvm \
        -DTVM_VERSION=0.27.0.post1 \
        -DUSE_LLVM="$LLVM_CONFIG" \
        -DUSE_Z3=ON \
        -DUSE_RANDOM=ON \
        -DUSE_THREADS=ON \
        -DUSE_GTEST=OFF \
        -DUSE_CUDA=OFF \
        -DUSE_CCACHE=OFF \
        -DINSTALL_DEV=ON \
        -DSUMMARIZE=ON; \
    grep -E '^USE_(LLVM|Z3|RANDOM|THREADS):' /build/CMakeCache.txt

# SRVNX_TVM_FFI_OPTIONAL_REGRESSION_GATE
RUN set -eu; \
    test "$(g++ -dumpfullversion)" = "15.2.0"; \
    cmake --build /build --parallel 2 --target \
        CMakeFiles/tvm_objs.dir/src/target/llvm/intrin_rule_llvm.cc.o \
        CMakeFiles/tvm_objs.dir/src/target/llvm/codegen_x86_64.cc.o \
        CMakeFiles/tvm_objs.dir/src/target/llvm/llvm_module.cc.o; \
    echo TVM_FFI_OPTIONAL_REGRESSION_PASS=1

RUN cmake --build /build --parallel "$(nproc)"

RUN cmake --install /build

RUN set -eu; \
    mkdir -p /output /runtime/lib /compiler/lib; \
    for name in \
        libtvm_runtime.so \
        libtvm_runtime_extra.so \
        libtvm_ffi.so \
        libtvm_compiler.so; \
    do \
        file="$(find /build /opt/tvm -name "$name" -type f | head -n 1)"; \
        test -n "$file"; \
        readelf -h "$file" | grep AArch64; \
        if [ "$name" = "libtvm_compiler.so" ]; then \
            cp "$file" /compiler/lib/; \
        else \
            cp "$file" /runtime/lib/; \
        fi; \
    done; \
    cp -a /src/tvm/python /compiler/; \
    cp -a /src/tvm/include /compiler/; \
    cp -a /src/tvm/3rdparty/tvm-ffi/include /compiler/ffi-include; \
    cp /build/CMakeCache.txt /output/; \
    git rev-parse HEAD > /output/TVM_COMMIT; \
    git -C 3rdparty/tvm-ffi rev-parse HEAD > /output/FFI_COMMIT

RUN set -eu; \
    export LD_LIBRARY_PATH=/runtime/lib:/compiler/lib; \
    for file in /runtime/lib/*.so /compiler/lib/*.so; do \
        ldd "$file" > /tmp/ldd-result 2>&1 || { cat /tmp/ldd-result; exit 1; }; \
        cat /tmp/ldd-result; \
        if grep -Ei 'not found|Error loading|Error relocating|libc\.so\.6|libonnxruntime' /tmp/ldd-result; then \
            exit 1; \
        fi; \
    done; \
    echo NATIVE_ELF_DEPENDENCY_PASS=1 > /output/VALIDATION.txt; \
    echo FULL_MODEL_EXECUTION_VERIFIED=0 >> /output/VALIDATION.txt; \
    echo PYTHON_FFI_VERIFIED=0 >> /output/VALIDATION.txt; \
    echo PRODUCTION_ACCEPTED=0 >> /output/VALIDATION.txt

RUN set -eu; \
    tar -czf /output/tvm-runtime-0.27.0.post1-arm64-musl.tar.gz -C /runtime .; \
    tar -czf /output/tvm-compiler-0.27.0.post1-arm64-musl.tar.gz -C /compiler .; \
    cd /output; \
    sha256sum *.tar.gz CMakeCache.txt TVM_COMMIT FFI_COMMIT VALIDATION.txt > SHA256SUMS; \
    for file in *.tar.gz; do \
        test "$(stat -c %s "$file")" -le 268435456; \
    done; \
    test "$(du -sb /output | cut -f1)" -le 536870912

FROM scratch AS artifact
COPY --from=build /output/ /

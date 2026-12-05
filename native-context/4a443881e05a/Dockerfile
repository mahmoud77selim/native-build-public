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

# SRVNX_TVM_MEMORY_OVERFLOW_SOURCE_GATE
RUN set -eu; \
    echo 'b832df06f83c2637f26624ce1d7d6cb9b5263392ded5830414f4080b2b32c2dc  src/relax/transform/static_plan_block_memory.cc' | sha256sum -c -; \
    printf '%s' 'LS0tIGEvc3JjL3JlbGF4L3RyYW5zZm9ybS9zdGF0aWNfcGxhbl9ibG9ja19tZW1vcnkuY2MKKysrIGIvc3JjL3JlbGF4L3RyYW5zZm9ybS9zdGF0aWNfcGxhbl9ibG9ja19tZW1vcnkuY2MKQEAgLTI0Myw3ICsyNDMsOSBAQAogICAgIC8vIFN0ZXAgMi4gR2V0IHRoZSByYW5nZSBvZiBtZW1vcnkgYmxvY2tzIGluIFtzaXplIC8gbWF0Y2hfcmFuZ2VfLCBzaXplICogbWF0Y2hfcmFuZ2VfKQogICAgIGF1dG8gYmVnaW4gPSBwb29sLmxvd2VyX2JvdW5kKHNpemUgLyBtYXRjaF9yYW5nZV8pOwogICAgIGF1dG8gbWlkID0gcG9vbC5sb3dlcl9ib3VuZChzaXplKTsKLSAgICBhdXRvIGVuZCA9IHBvb2wudXBwZXJfYm91bmQoc2l6ZSAqIG1hdGNoX3JhbmdlXyk7CisgICAgYXV0byBlbmQgPSBzaXplID4gc3RkOjpudW1lcmljX2xpbWl0czxpbnQ2NF90Pjo6bWF4KCkgLyBtYXRjaF9yYW5nZV8KKyAgICAgICAgICAgICAgICAgICA/IHBvb2wuZW5kKCkKKyAgICAgICAgICAgICAgICAgICA6IHBvb2wudXBwZXJfYm91bmQoc2l6ZSAqIG1hdGNoX3JhbmdlXyk7CiAgICAgLy8gU3RlcCAzLiBTZWFyY2ggZm9yIG1lbW9yeSBibG9jayB0aGF0IGVxdWFscyBvciBpcyBsYXJnZXIgdGhhbiB0aGUgcmVxdWVzdGVkIHNpemUuCiAgICAgaWYgKG1pZCAhPSBlbmQpIHsKICAgICAgIFN0b3JhZ2VUb2tlbiBhdmFpbGFibGVfdG9rZW4gPSBtaWQtPnNlY29uZDsKQEAgLTQ4NCw2ICs0ODYsMjEgQEAKICAqIFxyZXR1cm4gVGhlIHVwcGVyLWJvdW5kZWQgc2hhcGUuIFdoZW4gYSBkaW1lbnNpb24ncyB1cHBlciBib3VuZAogICogY2Fubm90IGJlIGRldGVybWluZWQsIHdlIGtlZXAgdGhlIGRpbWVuc2lvbiB1bmNoYW5nZWQuCiAgKi8KKworYm9vbCBGaXRzU3RvcmFnZUNvZWZmaWNpZW50KGNvbnN0IGZmaTo6QXJyYXk8UHJpbUV4cHI+JiBzaGFwZSwKKyAgICAgICAgICAgICAgICAgICAgICAgICAgICBETERhdGFUeXBlIGR0eXBlKSB7CisgIGZmaTo6QmlnSW50IGNvZWZmaWNpZW50ID0gUHJpbVR5cGUoZHR5cGUpLlN0b3JhZ2VCeXRlcygpOworICBmb3IgKGNvbnN0IFByaW1FeHByJiBkaW0gOiBzaGFwZSkgeworICAgIGlmIChjb25zdCBhdXRvKiBpbW0gPSBkaW0uYXM8SW50SW1tTm9kZT4oKSkgeworICAgICAgaWYgKGltbS0+dmFsdWUgPCAwKSB7CisgICAgICAgIHJldHVybiBmYWxzZTsKKyAgICAgIH0KKyAgICAgIGNvZWZmaWNpZW50ICo9IGltbS0+dmFsdWU7CisgICAgfQorICB9CisgIHJldHVybiBjb2VmZmljaWVudC5hczxpbnQ2NF90PigpLmhhc192YWx1ZSgpOworfQorCiBmZmk6OkFycmF5PFByaW1FeHByPiBHZXRVcHBlckJvdW5kU2hhcGUoZmZpOjpBcnJheTxQcmltRXhwcj4gc2hhcGUsIHN5bTo6QW5hbHl6ZXJPYmoqIGFuYSwKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICBjb25zdCBmZmk6Ok1hcDx0aXJ4OjpWYXIsIHN5bTo6SW50U2V0PiYgZG9tX21hcCkgewogICAvLyBVc2UgdGhlIHVwcGVyIGJvdW5kcyBvZiBUSVIgdmFycyBhcyB0aGVpciB2YWx1ZXMuCkBAIC02NjEsNiArNjc4LDE4IEBACiAgICAgLy8gaWYgdGhlIHVwcGVyIGJvdW5kcyBvZiBzb21lIHZhcmlhYmxlcyBhcmUgbm90IHByb3ZpZGVkLgogICAgIGZmaTo6QXJyYXk8UHJpbUV4cHI+IHVwcGVyX2JvdW5kZWRfc2hhcGUgPQogICAgICAgICBHZXRVcHBlckJvdW5kU2hhcGUoc2hhcGUtPnZhbHVlcywgYW5hbHl6ZXJfLCBkb21fbWFwXyk7CisKKyAgICBpZiAoIUZpdHNTdG9yYWdlQ29lZmZpY2llbnQodXBwZXJfYm91bmRlZF9zaGFwZSwKKyAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdHktPmR0eXBlLnZhbHVlKCktPmR0eXBlKSkgeworICAgICAgdXBwZXJfYm91bmRlZF9zaGFwZSA9IHNoYXBlLT52YWx1ZXM7CisgICAgfQorCisgICAgaWYgKCFGaXRzU3RvcmFnZUNvZWZmaWNpZW50KHVwcGVyX2JvdW5kZWRfc2hhcGUsCisgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIHR5LT5kdHlwZS52YWx1ZSgpLT5kdHlwZSkpIHsKKyAgICAgIFNldFRva2VucyhjYWxsLCBUb2tlbnMoKSk7CisgICAgICByZXR1cm4gVG9rZW5zKCk7CisgICAgfQorCiAKICAgICAvLyBDcmVhdGUgYW5kIHNldCB0b2tlbi4KICAgICBTdHJpbmdJbW0gc3RvcmFnZV9zY29wZSA9IGNhbGwtPmFyZ3NbM10uYXNfb3JfdGhyb3c8U3RyaW5nSW1tPigpOwpAQCAtOTg4LDYgKzEwMTcsMTIgQEAKICAgICAgIFRWTV9GRklfSUNIRUNLX05PVE5VTEwoc2hhcGUpOwogICAgICAgZmZpOjpBcnJheTxQcmltRXhwcj4gdXBwZXJfYm91bmRlZF9zaGFwZSA9CiAgICAgICAgICAgR2V0VXBwZXJCb3VuZFNoYXBlKHNoYXBlLT52YWx1ZXMsIGFuYV8uZ2V0KCksIGRvbV9tYXBfKTsKKworICAgICAgaWYgKCFGaXRzU3RvcmFnZUNvZWZmaWNpZW50KHVwcGVyX2JvdW5kZWRfc2hhcGUsCisgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgdHktPmR0eXBlLnZhbHVlKCktPmR0eXBlKSkgeworICAgICAgICByZXR1cm4gRXhwck11dGF0b3I6OlZpc2l0RXhwcl8oY2FsbCk7CisgICAgICB9CisKICAgICAgIGlmICghSXNTdGF0aWNTaGFwZShzaGFwZS0+dmFsdWVzKSkgewogICAgICAgICBUVk1fRkZJX0lDSEVDSyghdHktPklzVW5rbm93bkR0eXBlKCkpOwogICAgICAgICBUVk1fRkZJX0lDSEVDS19FUSh0eS0+ZHR5cGUudmFsdWUoKS0+ZHR5cGUsCg==' | base64 -d > /tmp/srvnx-memory.patch; \
    echo '521dd222fc707f5a17ee5e57d4f825b672dae3dbd22a1553f17c8922a7c9bda3  /tmp/srvnx-memory.patch' | sha256sum -c -; \
    git apply --check /tmp/srvnx-memory.patch; \
    git apply /tmp/srvnx-memory.patch; \
    echo '2eb406876de70a129240180ffa74072b4e038748f6dbdc39b98f9a5dfd91a80b  src/relax/transform/static_plan_block_memory.cc' | sha256sum -c -; \
    git apply --reverse --check /tmp/srvnx-memory.patch; \
    rm -f /tmp/srvnx-memory.patch; \
    echo TVM_MEMORY_OVERFLOW_SOURCE_GATE_PASS=1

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


# SRVNX_TVM_MEMORY_PLANNER_COMPILE_GATE
RUN set -eu; \
    TARGET="$(samu -C /build -t targets all | awk -F: '/\/static_plan_block_memory\.cc\.o:/ {print $1}')"; \
    test -n "$TARGET"; \
    test "$(printf '%s\n' "$TARGET" | wc -l)" -eq 1; \
    cmake --build /build --parallel 2 --target "$TARGET"; \
    test -s "/build/$TARGET"; \
    readelf -h "/build/$TARGET" | grep AArch64; \
    echo TVM_MEMORY_PLANNER_COMPILE_GATE_PASS=1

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
    sha256sum src/relax/transform/static_plan_block_memory.cc > /output/MEMORY_PLANNER_SOURCE_SHA256; \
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
    echo TVM_MEMORY_PLANNER_COMPILE_GATE_PASS=1 >> /output/VALIDATION.txt; \
    echo FULL_MODEL_EXECUTION_VERIFIED=0 >> /output/VALIDATION.txt; \
    echo PYTHON_FFI_VERIFIED=0 >> /output/VALIDATION.txt; \
    echo PRODUCTION_ACCEPTED=0 >> /output/VALIDATION.txt

RUN set -eu; \
    tar -czf /output/tvm-runtime-0.27.0.post1-arm64-musl.tar.gz -C /runtime .; \
    tar -czf /output/tvm-compiler-0.27.0.post1-arm64-musl.tar.gz -C /compiler .; \
    cd /output; \
    sha256sum *.tar.gz CMakeCache.txt TVM_COMMIT FFI_COMMIT VALIDATION.txt MEMORY_PLANNER_SOURCE_SHA256 > SHA256SUMS; \
    for file in *.tar.gz; do \
        test "$(stat -c %s "$file")" -le 268435456; \
    done; \
    test "$(du -sb /output | cut -f1)" -le 536870912

FROM scratch AS artifact
COPY --from=build /output/ /

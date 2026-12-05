FROM python@sha256:9ef1a599f863231c3d91e941389bfdc4a2d6070557243d54df1a4e57015b960e AS build

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    CMAKE_BUILD_PARALLEL_LEVEL=2 \
    MAX_JOBS=2 \
    CC=/usr/bin/gcc \
    CXX=/usr/bin/g++

RUN set -eux; \
    test "$(uname -m)" = aarch64; \
    python -c 'import sys,sysconfig; assert sys.version_info[:2]==(3,13); assert "musl" in sysconfig.get_config_var("SOABI")'; \
    apk add --no-cache --simulate \
        build-base=0.5-r4 \
        cmake=4.2.3-r0 \
        samurai=1.2-r8 \
        protobuf-dev=31.1-r1 \
        protoc=31.1-r1 \
        abseil-cpp-dev=20250814.1-r0 \
        curl ca-certificates binutils; \
    apk add --no-cache \
        build-base=0.5-r4 \
        cmake=4.2.3-r0 \
        samurai=1.2-r8 \
        protobuf-dev=31.1-r1 \
        protoc=31.1-r1 \
        abseil-cpp-dev=20250814.1-r0 \
        curl ca-certificates binutils; \
    protoc --version | grep -Fx 'libprotoc 31.1'

WORKDIR /sources

RUN set -eux; \
    curl -fsSL \
      'https://files.pythonhosted.org/packages/3f/62/bc2dfadb63ecf04cb2d65a6b17751863039d36c65de51d6a3128ab35f1e7/onnx-1.23.2.tar.gz' \
      -o onnx-1.23.2.tar.gz; \
    curl -fsSL \
      'https://files.pythonhosted.org/packages/bc/2d/4ce5532f433dfae6dc96ed4abd7a0e18106a63666bce8eb878d9ffdc0610/ml_dtypes-0.7.0.tar.gz' \
      -o ml_dtypes-0.7.0.tar.gz; \
    echo '008cb0467b2bbee41448acc7da8b6f4e704624cb0d327a2d5adafc7ce19bc5b8  onnx-1.23.2.tar.gz' | sha256sum -c -; \
    echo '67fd890fb09d1e068cfe1b4dc8e204430ae7632102b4a4f854b093b6f02b3950  ml_dtypes-0.7.0.tar.gz' | sha256sum -c -; \
    tar -xzf onnx-1.23.2.tar.gz; \
    tar -xzf ml_dtypes-0.7.0.tar.gz; \
    test -f ml_dtypes-0.7.0/third_party/eigen/Eigen/Core

RUN mkdir -p /wheels /dependencies /output

RUN cat > /dependencies/runtime.lock <<'EOF'
numpy==2.5.5 --hash=sha256:4302902ebf82d37f446664757be59db53587822c8b35f16368ca69fe66ec4315
typing-extensions==4.16.0 --hash=sha256:481caa481374e813c1b176ada14e97f1f67a4539ce9cfeb3f350d78d6370c2e8
protobuf==7.36.2 --hash=sha256:bdb3a345d48db958e6ce1f18e508beb0cc981d64f24088427549c866cd039f1e
EOF

RUN cat > /dependencies/build-constraints.txt <<'EOF'
numpy==2.5.5
nanobind==2.15.0
protobuf==6.31.1
scikit-build-core==1.1.2
typing-extensions==4.16.0
EOF

RUN set -eux; \
    python -m pip download \
        --only-binary=:all: \
        --require-hashes \
        --dest=/dependencies \
        -r /dependencies/runtime.lock; \
    python -m pip install \
        --no-index \
        --find-links=/dependencies \
        --require-hashes \
        -r /dependencies/runtime.lock

RUN set -eux; \
    curl -fsSL \
      'https://files.pythonhosted.org/packages/d8/72/16a606cbea58be568475f450ece121b3fd62cffb390fd0f8eb8b410904f5/nanobind-2.15.0-py3-none-any.whl' \
      -o /dependencies/nanobind-2.15.0-py3-none-any.whl; \
    echo '91dae9305c6242cf63ab11a5c41594e234e7a22fd9fcc2c5c4ba80724abc1787  /dependencies/nanobind-2.15.0-py3-none-any.whl' | sha256sum -c -

RUN set -eux; \
    python -m pip wheel \
        --no-deps \
        --only-binary=:all: \
        --build-constraint=/dependencies/build-constraints.txt \
        --wheel-dir=/wheels \
        /sources/ml_dtypes-0.7.0

RUN set -eux; \
    python -m pip install --no-deps /wheels/ml_dtypes-*.whl; \
    python -c 'import ml_dtypes as m; import numpy as n; assert m.__version__=="0.7.0"; a=n.array([1.0,2.0],dtype=m.bfloat16); assert a.astype(n.float32).tolist()==[1.0,2.0]'; \
    echo ML_DTYPES_NATIVE_TEST_PASS=1

RUN set -eux; \
    python -m pip install \
        --no-index \
        --no-deps \
        /dependencies/nanobind-2.15.0-py3-none-any.whl; \
    python -c 'import nanobind,importlib.metadata as m; assert m.version("nanobind")=="2.15.0"'; \
    NANOBIND_DIR="$(python -m nanobind --cmake_dir)"; \
    test -d "$NANOBIND_DIR"; \
    test -f "$NANOBIND_DIR/nanobind-config.cmake"; \
    echo "NANOBIND_CMAKE_DIR=$NANOBIND_DIR"; \
    echo NANOBIND_DISCOVERY_REGRESSION_PASS=1; \
    CMAKE_ARGS="-Dnanobind_DIR=$NANOBIND_DIR -DFETCHCONTENT_FULLY_DISCONNECTED=ON -DONNX_USE_PROTOBUF_SHARED_LIBS=ON -DBUILD_SHARED_LIBS=OFF -DONNX_BUILD_TESTS=OFF" \
    python -m pip wheel \
        --no-deps \
        --only-binary=:all: \
        --find-links=/dependencies \
        --build-constraint=/dependencies/build-constraints.txt \
        --wheel-dir=/wheels \
        /sources/onnx-1.23.2

FROM python@sha256:9ef1a599f863231c3d91e941389bfdc4a2d6070557243d54df1a4e57015b960e AS validation

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

RUN apk add --no-cache \
    libgcc=15.2.0-r5 \
    libstdc++=15.2.0-r5 \
    libprotobuf=31.1-r1 \
    binutils

COPY --from=build /wheels /wheels
COPY --from=build /dependencies /dependencies

RUN set -eux; \
    python -m pip install \
        --no-index \
        --find-links=/dependencies \
        --require-hashes \
        -r /dependencies/runtime.lock; \
    python -m pip install \
        --no-index \
        --no-deps \
        /wheels/ml_dtypes-*.whl \
        /wheels/onnx-*.whl; \
    python -m pip check

RUN python - <<'PYTEST'
import sys
import pathlib
import platform
import importlib.metadata
import importlib.util
import subprocess
import numpy as np
import ml_dtypes
import onnx
from onnx import helper, TensorProto
from onnx.reference import ReferenceEvaluator

assert platform.machine() == "aarch64"
assert sys.version_info[:2] == (3, 13)

assert onnx.__version__ == "1.23.2"
assert ml_dtypes.__version__ == "0.7.0"
assert np.__version__ == "2.5.5"

assert importlib.metadata.version("protobuf") == "7.36.2"
assert importlib.util.find_spec("onnxruntime") is None

values = np.array([1.0, 2.0], dtype=ml_dtypes.bfloat16)
np.testing.assert_array_equal(
    values.astype(np.float32),
    np.array([1.0, 2.0], dtype=np.float32)
)

graph = helper.make_graph(
    [helper.make_node("Add", ["x", "x"], ["y"])],
    "native_frontend_validation",
    [helper.make_tensor_value_info("x", TensorProto.FLOAT, [4])],
    [helper.make_tensor_value_info("y", TensorProto.FLOAT, [4])]
)

model = helper.make_model(
    graph,
    opset_imports=[helper.make_opsetid("", 15)]
)

onnx.checker.check_model(model)

serialized = model.SerializeToString()
restored = onnx.load_model_from_string(serialized)

onnx.checker.check_model(restored)

x = np.arange(4, dtype=np.float32)

output = ReferenceEvaluator(restored).run(
    None, {"x": x}
)[0]

np.testing.assert_array_equal(output, x + x)

count = 0

for name in ("onnx", "ml_dtypes"):
    dist = importlib.metadata.distribution(name)

    for entry in dist.files or []:
        if not str(entry).endswith(".so"):
            continue

        library = pathlib.Path(dist.locate_file(entry))

        header = subprocess.check_output(
            ["readelf", "-h", str(library)], text=True
        )

        dynamic = subprocess.check_output(
            ["readelf", "-d", str(library)], text=True
        )

        assert "AArch64" in header
        assert "libc.so.6" not in dynamic
        assert "onnxruntime" not in dynamic.lower()

        count += 1

assert count >= 2

maps = pathlib.Path("/proc/self/maps").read_text().lower()

assert "onnxruntime" not in maps
assert "libc.so.6" not in maps

print("ONNX_VERSION=" + onnx.__version__)
print("ML_DTYPES_VERSION=" + ml_dtypes.__version__)
print("NATIVE_EXTENSIONS_VERIFIED=" + str(count))
print("ONNX_MODEL_SERIALIZATION_PASS=1")
print("ONNX_REFERENCE_EXECUTION_PASS=1")
print("ML_DTYPES_FUNCTIONAL_PASS=1")
print("ONNXRUNTIME_DEPENDENCY_COUNT=0")

pathlib.Path("/validation.txt").write_text(
    "ONNX_NATIVE_IMPORT_PASS=1\n"
    "ML_DTYPES_NATIVE_IMPORT_PASS=1\n"
    "ONNX_MODEL_SERIALIZATION_PASS=1\n"
    "ONNX_REFERENCE_EXECUTION_PASS=1\n"
    "ML_DTYPES_FUNCTIONAL_PASS=1\n"
    "ARM64_NATIVE_EXTENSIONS_PASS=1\n"
    "ONNXRUNTIME_DEPENDENCY_COUNT=0\n"
    "TVM_RECOMPILED=0\n"
    "FFI_RECOMPILED=0\n"
    "FULL_PIPER_MODEL_EXECUTION_VERIFIED=0\n"
)
PYTEST

RUN set -eux; \
    mkdir -p /output; \
    cp /wheels/*.whl /output/; \
    cp /validation.txt /output/VALIDATION.txt; \
    python -m pip freeze > /output/RUNTIME-PACKAGES.txt; \
    apk info -v > /output/APK-PACKAGES.txt; \
    cd /output; \
    sha256sum *.whl VALIDATION.txt RUNTIME-PACKAGES.txt APK-PACKAGES.txt > SHA256SUMS

FROM scratch AS artifact
COPY --from=validation /output/ /

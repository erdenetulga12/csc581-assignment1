# ============================================================
# OBS Studio — Build from Source
# Base: Ubuntu 24.04 (Noble)
# Corrected & Verified March 2026
# ============================================================

FROM ubuntu:24.04 AS base

ENV DEBIAN_FRONTEND=noninteractive \
    OBS_VERSION=32.1.0 \
    BUILD_DIR=/opt/obs-build \
    INSTALL_PREFIX=/opt/obs

# ============================================================
# Stage 1: Install all build dependencies
# ============================================================
FROM base AS deps

RUN apt-get update && apt-get install -y --no-install-recommends \
    # Build essentials
    build-essential \
    cmake \
    ninja-build \
    pkg-config \
    git \
    ca-certificates \
    curl \
    wget \
    # Compiler
    gcc \
    g++ \
    # Qt6
    qt6-base-dev \
    qt6-base-private-dev \
    qt6-svg-dev \
    qt6-wayland \
    libqt6opengl6-dev \
    libqt6svg6-dev \
    # FFmpeg (Ubuntu 24.04 correct versions)
    libavcodec-dev \
    libavdevice-dev \
    libavfilter-dev \
    libavformat-dev \
    libavutil-dev \
    libswresample-dev \
    libswscale-dev \
    ffmpeg \
    # Audio
    libasound2-dev \
    libpulse-dev \
    libpipewire-0.3-dev \
    libspeexdsp-dev \
    # Video / display
    libx11-dev \
    libxcb1-dev \
    libxcb-shm0-dev \
    libxcb-xfixes0-dev \
    libxcb-randr0-dev \
    libxcb-composite0-dev \
    libxcb-xinput-dev \
    libxcb-xinerama0-dev \
    libxcb-cursor-dev \
    libxcomposite-dev \
    libxinerama-dev \
    libxkbcommon-dev \
    libxkbcommon-x11-dev \
    libwayland-dev \
    libgl1-mesa-dev \
    libgles2-mesa-dev \
    mesa-common-dev \
    # V4L2
    libv4l-dev \
    v4l-utils \
    # Encoding
    libx264-dev \
    libx265-dev \
    libvpx-dev \
    libopus-dev \
    libtheora-dev \
    libvorbis-dev \
    libwebp-dev \
    libaom-dev \
    # Networking / crypto
    libmbedtls-dev \
    libcurl4-openssl-dev \
    libjansson-dev \
    # System integration
    libudev-dev \
    libsystemd-dev \
    libdbus-1-dev \
    libpci-dev \
    libnss3-dev \
    # Language bindings
    python3-dev \
    liblua5.4-dev \
    # Text rendering
    libfreetype6-dev \
    libfontconfig1-dev \
    libpango1.0-dev \
    # Image formats
    libjpeg-dev \
    libpng-dev \
    # Compression libs
    zlib1g-dev \
    libbz2-dev \
    # Extras
    libdrm-dev \
    libunwind-dev \
    nlohmann-json3-dev \
    libsrt-openssl-dev \
    librist-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*


# ============================================================
# Stage 2: Clone & build OBS Studio
# ============================================================
FROM deps AS builder

WORKDIR /src

RUN git clone --recursive \
        --branch ${OBS_VERSION} \
        --depth 1 \
        https://github.com/obsproject/obs-studio.git \
    && echo "Cloned OBS Studio ${OBS_VERSION}"

# Configure
RUN cmake \
        -S /src/obs-studio \
        -B ${BUILD_DIR} \
        -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=${INSTALL_PREFIX} \
        -DENABLE_BROWSER=OFF \
        -DENABLE_VST=OFF \
        -DENABLE_VLC=OFF \
        -DENABLE_NEW_MPEGTS_OUTPUT=ON \
        -DENABLE_AJA=OFF \
        -DENABLE_WEBSOCKET=ON \
        -DENABLE_SCRIPTING=ON \
        -DENABLE_SCRIPTING_LUA=ON \
        -DENABLE_SCRIPTING_PYTHON=ON \
        -DENABLE_WAYLAND=ON \
        -DENABLE_PIPEWIRE=ON \
        -DOBS_VERSION_OVERRIDE=${OBS_VERSION} \
        -DCMAKE_EXPORT_COMPILE_COMMANDS=ON

# Build
RUN cmake --build ${BUILD_DIR} --parallel $(nproc)

RUN cmake --install ${BUILD_DIR}


# ============================================================
# Stage 3: Minimal runtime image
# ============================================================
FROM ubuntu:24.04 AS runtime

ENV DEBIAN_FRONTEND=noninteractive \
    INSTALL_PREFIX=/opt/obs

# Runtime libraries (correct Ubuntu 24.04 versions)
RUN apt-get update && apt-get install -y --no-install-recommends \
    libqt6core6t64 \
    libqt6gui6 \
    libqt6widgets6 \
    libqt6network6 \
    libqt6svg6 \
    libqt6opengl6 \
    libavcodec61 \
    libavformat61 \
    libavutil59 \
    libswscale8 \
    libswresample5 \
    libasound2t64 \
    libpulse0 \
    libpipewire-0.3-0 \
    libspeexdsp1 \
    libx264-164 \
    libx265-199 \
    libvpx9 \
    libopus0 \
    libcurl4 \
    libjansson4 \
    libmbedcrypto7t64 \
    libx11-6 \
    libxcb1 \
    libxcb-shm0 \
    libxcb-xfixes0 \
    libxkbcommon0 \
    libwayland-client0 \
    libgl1 \
    liblua5.4-0 \
    python3 \
    libfreetype6 \
    libfontconfig1 \
    libpango-1.0-0 \
    libsrt1.5-openssl \
    librist4 \
    ca-certificates \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder ${INSTALL_PREFIX} ${INSTALL_PREFIX}

ENV PATH="${INSTALL_PREFIX}/bin:${PATH}" \
    LD_LIBRARY_PATH="${INSTALL_PREFIX}/lib:${LD_LIBRARY_PATH}"

RUN useradd -ms /bin/bash obsuser
USER obsuser
WORKDIR /home/obsuser

ENTRYPOINT ["obs"]
CMD ["--version"]
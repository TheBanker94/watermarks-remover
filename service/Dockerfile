# Core HTTP service image: text Layer A, file/metadata cleaners, and the
# optional system tools (exiftool / qpdf / ghostscript / c2patool) those
# cleaners shell out to.
#
# Build from the repository root (build context = service/):
#   docker build -f service/Dockerfile -t watermarks-remover service/
#
# Run (HTTP on loopback host port, unprivileged, read-only rootfs):
#   docker run --rm -p 127.0.0.1:8765:8765 \
#     --read-only --tmpfs /tmp \
#     watermarks-remover
#
# Any CLI stays runnable by overriding the command:
#   docker run --rm -v "$(pwd):/data" watermarks-remover \
#     /app/scripts/clean_file.py /data/notes.md -o /data/notes.cleaned.md
#
# Hardening mirrors the backend images:
#   - base image pinned by digest (no moving tag drift)
#   - c2patool pinned by release tag + sha256 (amd64) or crate version (arm64)
#   - pip pinned (no unpinned bootstrap step)
#   - runs as an unprivileged user (a parser bug in a crafted file can no
#     longer write files as root inside the container)

ARG C2PATOOL_VERSION=c2patool-v0.27.15
ARG C2PATOOL_SHA256=7a035b727a6cdda8ad08d98fe94b3c20febee4aea4e7c1de02571b295730faf0
# crates.io version matching C2PATOOL_VERSION, used for the from-source path.
ARG C2PATOOL_CRATE_VERSION=0.27.15
ARG VERSION=dev
# Set by BuildKit; selects the c2patool stage below. Declared before the first
# FROM so it can be interpolated into a FROM line.
ARG TARGETARCH

# python:3.14-slim multi-arch index digest (linux/amd64 + linux/arm64 + ...).
# Pinning the *index* rather than one platform manifest is what lets an arm64
# host build a native arm64 image instead of an emulated amd64 one.
FROM python:3.14-slim@sha256:ce40764625a4ff50df3548277632e7f96c4e77fe75fa848aae9885476e7df5a4 AS base

# ---------------------------------------------------------------------------
# c2patool, per target architecture.
#
# Upstream (contentauth/c2pa-rs) publishes a prebuilt Linux binary for x86_64
# ONLY -- no release has ever carried an aarch64-unknown-linux-gnu asset. The
# previous single-stage build downloaded that x86_64 tarball unconditionally,
# so a native arm64 image (what this Dockerfile produces on Apple Silicon)
# shipped a binary the kernel cannot run:
#
#   rosetta error: failed to open elf at /lib64/ld-linux-x86-64.so.2
#
# c2patool then failed every probe, and since it exits non-zero for a clean
# asset too, C2PA inspection silently degraded to "inconclusive" on every
# image. On arm64 we therefore build it from crates.io instead; amd64 keeps
# the pinned, checksum-verified release binary (no Rust toolchain in CI).
#
# Both stages leave the binary at /out/c2patool.
# ---------------------------------------------------------------------------

FROM base AS c2patool-amd64
ARG C2PATOOL_VERSION
ARG C2PATOOL_SHA256
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /out \
    && curl -fsSL -o /tmp/c2patool.tar.gz \
        "https://github.com/contentauth/c2pa-rs/releases/download/${C2PATOOL_VERSION}/${C2PATOOL_VERSION}-x86_64-unknown-linux-gnu.tar.gz" \
    && echo "${C2PATOOL_SHA256}  /tmp/c2patool.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/c2patool.tar.gz -C /tmp \
    && install -m 0755 /tmp/c2patool/c2patool /out/c2patool \
    && rm -rf /tmp/c2patool /tmp/c2patool.tar.gz

# rust:1-slim-trixie matches the Debian release of python:3.14-slim (trixie),
# so the glibc the binary links against is the one present at runtime.
FROM rust:1-slim-trixie AS c2patool-arm64
ARG C2PATOOL_CRATE_VERSION
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        clang \
        cmake \
        libssl-dev \
        pkg-config \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /out \
    && cargo install c2patool --version "${C2PATOOL_CRATE_VERSION}" --locked --root /usr/local \
    && install -m 0755 /usr/local/bin/c2patool /out/c2patool \
    && rm -rf /usr/local/cargo/registry

# Resolves to c2patool-amd64 or c2patool-arm64. Unselected stages are never
# built, so an amd64 build never pulls the Rust toolchain image.
FROM c2patool-${TARGETARCH} AS c2patool

# ---------------------------------------------------------------------------
# Runtime image
# ---------------------------------------------------------------------------

FROM base

ARG VERSION

# ghostscript backs the PDF `deep_images` pass (chasing metadata carried
# inside images embedded in a PDF); without it that option degrades to a
# "install ghostscript for the deep image pass" note.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        ghostscript \
        libarchive-zip-perl \
        libimage-exiftool-perl \
        passwd \
        qpdf \
    && rm -rf /var/lib/apt/lists/*

COPY --from=c2patool /out/c2patool /usr/local/bin/c2patool

COPY scripts /app/scripts

# COPY preserves the source modes, so a build host with a restrictive umask
# (e.g. 027) lands these as 0640/0750 root:root -- unreadable and untraversable
# for the unprivileged runtime user below, and the image only fails at
# container start. Normalize explicitly instead of inheriting the builder's
# umask: world-readable everywhere, execute bit for directories only (#131).
RUN chmod -R a+rX /app/scripts

RUN python3 -m pip install --no-cache-dir "pip==26.2.1"

# Unprivileged runtime user. The service only reads request bodies and writes
# to temp files / stdout, so nothing under /app needs root.
RUN useradd --create-home --uid 10001 --shell /usr/sbin/nologin remover
USER remover

ENV WATERMARKS_SERVER_VERSION=${VERSION} \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app
EXPOSE 8765
ENTRYPOINT ["python3"]
CMD ["/app/scripts/server.py", "--host", "0.0.0.0"]

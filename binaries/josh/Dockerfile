FROM rust:1.101.0-bookworm@sha256:2c873f08f668851095c2df73442a1a3097ba696d5a3ad46b05b52b69cf6b2e19

RUN apt-get update && apt-get install -y --no-install-recommends cmake libssl-dev pkg-config && rm -rf /var/lib/apt/lists/*

WORKDIR /src
COPY . .
ARG VERSION
ENV CARGO_INCREMENTAL=0
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/usr/local/cargo/git \
    JOSH_VERSION=${VERSION} cargo build --locked --release -p josh-cli --bin josh --bin josh-filter
RUN mkdir /out && cp target/release/josh target/release/josh-filter LICENSE /out/ \
    && /out/josh --version && /out/josh-filter --help >/dev/null

FROM scratch AS binaries
COPY --from=0 /out/ /

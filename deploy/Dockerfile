# flinch — one image, two binaries, a React UI baked at build time.
# Node exists only in the builder stage; the runtime is Rust + static assets.
# Base images are pinned by digest; Dependabot moves tag and digest together.
FROM node:22-alpine@sha256:fe4f6d74e20370acb04ad889077d14d0f64a9c8ea6a42bc60cddf1e844699914 AS ui
WORKDIR /build/frontend
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY frontend/ .
RUN npm run build

FROM rust:1.100-alpine@sha256:1906bb6dd3d6de828a5b0707f06fb35c1f1de4e79c3bceb0193df54e7caa6d32 AS builder
WORKDIR /build
# cmake, g++ and libclang (bindgen) build HiGHS, the eviction planner's MILP solver, from source.
RUN apk add --no-cache musl-dev cmake g++ make clang-dev
# Linked dynamically against musl: bindgen's build script must dlopen libclang,
# which a static musl binary cannot. The runtime stage carries the C++ runtime.
ENV RUSTFLAGS="-C target-feature=-crt-static"
COPY Cargo.toml Cargo.lock ./
COPY crates ./crates
RUN cargo build --release --locked -p flinch-archive --bin flinch-arrd --bin flinch-fit \
    && cargo build --release --locked -p flinch-web --bin flinch-web --bin flinch-demo

FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf
RUN apk upgrade --no-cache && apk add --no-cache ca-certificates tzdata libstdc++ libgcc && adduser -D -u 1000 flinch
WORKDIR /data
COPY --from=builder /build/target/release/flinch-arrd /usr/local/bin/flinch-arrd
COPY --from=builder /build/target/release/flinch-fit /usr/local/bin/flinch-fit
COPY --from=builder /build/target/release/flinch-web /usr/local/bin/flinch-web
COPY --from=builder /build/target/release/flinch-demo /usr/local/bin/flinch-demo
COPY --from=ui /build/frontend/dist /srv/web
ENV FLINCH_WEB_DIR=/srv/web
EXPOSE 7911
# Numeric, so Kubernetes can verify runAsNonRoot without the manifests' help.
USER 1000:1000
CMD ["/usr/local/bin/flinch-web"]

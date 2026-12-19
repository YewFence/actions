# resticprofile 备份 runner 镜像。
# 官方镜像只含 restic / rclone / resticprofile，不含 supercronic；
# 上游文档的容器调度模式就是在此基础上自行派生镜像加 supercronic 做前台调度。
# supercronic 的版本由同目录 mise.toml + mise.lock 锁定：构建时在 mise-tools 阶段
# 安装并校验，最终镜像只接收静态二进制，mise 本体不进入镜像。
# rclone 使用上游镜像自带版本，不由 mise 覆盖。
# 消费方：services 仓库的 edge/resticprofile 与 stump/backup-ops。
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS mise-tools
COPY --from=ghcr.io/jdx/mise:2026.12.13@sha256:6682e90f8cd46ac9f00398e130996b2bb9dfe371227c9d9d1d85ed4c2a2e94ae /usr/local/bin/mise /usr/local/bin/mise
# ca-certificates 的版本随 digest 锁定的 alpine 基础镜像走，无需单独 pin
# hadolint ignore=DL3018
RUN apk add --no-cache ca-certificates

ENV MISE_DATA_DIR=/mise \
    MISE_CONFIG_DIR=/mise \
    MISE_CACHE_DIR=/mise/cache
WORKDIR /app
COPY mise.toml mise.lock ./
RUN mise trust \
    && mise install --locked \
    && mkdir /out \
    && cp "$(mise which supercronic)" /out/supercronic \
    && cp "$(mise which jq)" /out/jq

FROM creativeprojects/resticprofile:0.35.0@sha256:3389194174cd2f5e5c811bd5bcce929413c1dd52b9f6ca17b43f0177baf30942 AS final

COPY --from=mise-tools /out/supercronic /usr/local/bin/supercronic
COPY --from=mise-tools /out/jq /usr/local/bin/jq

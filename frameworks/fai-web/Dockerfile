FROM debian:12-slim AS compiler
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates curl gcc git libc6-dev \
    && rm -rf /var/lib/apt/lists/*
ENV FAI_HOME=/opt/fai PATH=/opt/fai/bin:$PATH
RUN curl -fsSL --retry 3 https://github.com/Krzysztof-Cieslak/fai/releases/download/v0.3.2/install.sh -o /tmp/install.sh \
    && echo '57357d5778c64ee0da05c8f6bcc7aadc1bbde28bea57ec20ca0671e8f62fb17a  /tmp/install.sh' | sha256sum -c - \
    && sh /tmp/install.sh --version 0.3.2 --no-modify-path

FROM compiler AS build
WORKDIR /app
COPY fai.toml fai.lock ./
COPY src ./src
RUN fai build --locked --release --no-daemon --out /server

FROM debian:12-slim
COPY --from=build /server /server
USER 65534:65534
EXPOSE 8080 8081
ENTRYPOINT ["/server"]

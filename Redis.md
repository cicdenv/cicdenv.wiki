## Server
Redis-6+ with ACLs running on a local UDS only.

NOTE: systemd socket-activation is not supported

/etc/systemd/system/redis-server.service:
```ini
[Unit]
Description=Redis 6 at /var/run/redis/sock
After=docker.service

[Service]
ExecStart=/usr/bin/docker run --rm              \
    --name redis-server                         \
    -v /var/run/redis:/var/run/redis            \
    --entrypoint /usr/local/bin/redis-server    \
    redis                                       \
    --port 0                                    \
    --bind 127.0.0.1                            \
    --unixsocket /var/run/redis/sock            \
    --unixsocketperm 777
ExecStartPost=/bin/bash -c 'while [[ ! -S /var/run/redis/sock ]]; do sleep 1; done'
ExecStartPost=/usr/bin/docker run --rm          \
    -v /var/run/redis/sock:/var/run/redis/sock  \
    --entrypoint /usr/local/bin/redis-cli       \
    redis                                       \
    -s /var/run/redis/sock                      \
    acl setuser `user` on >`pass` nocommands +setnx allkeys
ExecStartPost=/usr/bin/docker run --rm          \
    -v /var/run/redis/sock:/var/run/redis/sock  \
    --entrypoint /usr/local/bin/redis-cli       \
    redis                                       \
    -s /var/run/redis/sock                      \
    acl setuser default off
ExecStop=/usr/bin/docker run --rm               \
    -v /var/run/redis/sock:/var/run/redis/sock  \
    --entrypoint /usr/local/bin/redis-cli       \
    redis                                       \
    -s /var/run/redis/sock shutdown
Restart=always

[Install]
WantedBy=multi-user.target
```

Start:
```bash
systemctl daemon-reload
systemctl enable redis-server.service
systemctl start  redis-server.service
```

## Client
```bash
docker run --rm -it \
    -v /var/run/redis/sock:/var/run/redis/sock \
    --entrypoint /usr/local/bin/redis-cli \
    redis \
    -s /var/run/redis/sock 
```

### Docker
```
FROM ubuntu:18.04 as redis

ENV REDIS_VERSION 6.0.4
ENV REDIS_DOWNLOAD_URL http://download.redis.io/releases/redis-6.0.4.tar.gz
ENV REDIS_DOWNLOAD_SHA 3337005a1e0c3aa293c87c313467ea8ac11984921fab08807998ba765c9943de

RUN set -eux; \
      apt-get update; \
      apt-get install -y --no-install-recommends \
            ca-certificates \
            wget \
            \
            gcc \
            libc6-dev \
            libssl-dev \
            make \
            pkg-config \
      ; \
      rm -rf /var/lib/apt/lists/*;

RUN wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; \
      echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; \
      mkdir -p /usr/src/redis; \
      tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; \
      rm redis.tar.gz;

RUN   export BUILD_TLS=yes; \
      make -C /usr/src/redis -j "$(nproc)" all; \
      make -C /usr/src/redis install;

RUN redis-cli --version; which redis-cli
...
COPY --from=redis /usr/local/bin/redis-cli /usr/local/bin/
RUN redis-cli --version
```

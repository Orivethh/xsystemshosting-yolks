ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-bookworm-slim
RUN apt-get update && apt-get install -y git curl ca-certificates openssl sqlite3 python3 make gcc g++ ffmpeg && rm -rf /var/lib/apt/lists/*
RUN useradd -m -d /home/container container
USER container
ENV USER=container HOME=/home/container
WORKDIR /home/container
CMD ["/bin/bash"]

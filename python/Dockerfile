ARG PYTHON_VERSION=3.13
FROM python:${PYTHON_VERSION}-slim-bookworm
RUN apt-get update && apt-get install -y git curl ca-certificates openssl sqlite3 make gcc g++ ffmpeg && rm -rf /var/lib/apt/lists/*
RUN useradd -m -d /home/container container
USER container
ENV USER=container HOME=/home/container PATH=/home/container/.local/bin:$PATH
WORKDIR /home/container
CMD ["/bin/bash"]

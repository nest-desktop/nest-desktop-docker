FROM ubuntu:26.04
LABEL maintainer="Sebastian Spreizer <spreizer@web.de>"
ARG NEST_VERSION

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y \
    libgsl-dev \
    libltdl-dev \
    python3-pip

RUN apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install --upgrade pip && \
    python3 -m pip install nest-server nest-simulator

COPY ./entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 52425
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

FROM ubuntu:26.04
LABEL org.opencontainers.image.authors="Maciej Olędzki <maciej.oledzki@gmail.com>"
LABEL org.opencontainers.image.licenses="MIT"

ENV LC_ALL en_US.UTF-8
ENV DEBIAN_FRONTEND noninteractive
ENV DEBCONF_FRONTEND noninteractive

RUN apt-get update && apt-get install -y --fix-missing wget ca-certificates gettext-base locales patch && rm -rf /var/lib/apt/lists/*

# Set locale
RUN locale-gen --no-purge en_US.UTF-8

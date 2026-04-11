FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    openssh-server sudo \
    curl wget git vim nano \
    gcc g++ gdb make cmake \
    python3 python3-pip python3-venv \
    php \
    net-tools nmap netcat-openbsd \
    unzip zip \
    && rm -rf /var/lib/apt/lists/*

ENV SDKMAN_DIR=/opt/sdkman
RUN curl -s "https://get.sdkman.io" | bash
RUN echo 'sdkman_candidates_dir=/home/dev/.sdkman/candidates' >> /opt/sdkman/etc/config
RUN rm -rf /opt/sdkman/candidates && ln -s /home/dev/.sdkman/candidates /opt/sdkman/candidates


ENV PYENV_ROOT=/home/dev/.pyenv
RUN curl https://pyenv.run | bash

RUN mkdir /var/run/sshd

RUN useradd -m -s /bin/bash dev && \
    echo "dev:dev" | chpasswd && \
    usermod -aG sudo dev && \
    echo "dev ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

RUN chown -R dev:dev /home/dev && \
    chmod -R 777 /opt/sdkman

RUN echo 'export SDKMAN_DIR="/opt/sdkman"' >> /home/dev/.bashrc && \
    echo '[[ -s "/opt/sdkman/bin/sdkman-init.sh" ]] && source "/opt/sdkman/bin/sdkman-init.sh"' >> /home/dev/.bashrc && \
    echo 'export SDKMAN_CANDIDATES_DIR="/home/dev/.sdkman/candidates"' >> /home/dev/.bashrc && \
    echo 'export PYENV_ROOT="/home/dev/.pyenv"' >> /home/dev/.bashrc && \
    echo 'export PATH="/home/dev/.pyenv/bin:$PATH"' >> /home/dev/.bashrc && \
    echo 'eval "$(pyenv init -)"' >> /home/dev/.bashrc

RUN echo 'export TERM=xterm-256color' >> /home/dev/.bashrc && \
    echo 'PS1='"'"'\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '"'"'' >> /home/dev/.bashrc

RUN echo 'source ~/.bashrc' >> /home/dev/.bash_profile

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
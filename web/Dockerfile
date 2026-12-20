FROM ubuntu:resolute

ARG DEBIAN_FRONTEND=noninteractive

WORKDIR /home/ide

ENV WORK_ENV=/user/local/devenv
ENV SYSTEM_FILES="${WORK_ENV}/system"
ENV SYSTEM_CONFIGS="${SYSTEM_FILES}/.config"
ENV XDG_CONFIG_HOME="${SYSTEM_CONFIGS}"

COPY scripts/system/ $SYSTEM_FILES

# Core runtime tools and packages
RUN apt update && apt upgrade -y && \
    apt-get install -y --no-install-recommends build-essential \
    curl tmux gnupg openssh-client \
    ca-certificates git wget python3

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get install -y nodejs && \
    npm install -g yarn

# Setup SSH folder
RUN mkdir -p /root/.ssh

# Setup tmux environment
RUN mkdir -p /run/tmux/$(id -u) \
    && chmod 700 /run/tmux/$(id -u) \
    && chmod g+s /run/tmux \
    && if [ -f "${SYSTEM_CONFIGS}/.tmux.conf" ]; then mv "${SYSTEM_CONFIGS}/.tmux.conf" ~/.tmux.conf; fi

# Expose the default port for Eclipse Theia IDE
EXPOSE 3000

# Container keeps the bash shell free for TUI workflows
CMD ["bash"]

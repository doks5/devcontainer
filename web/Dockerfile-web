# ==========================================
# Stage 1: Build Eclipse Theia and Download Extensions
# ==========================================
FROM ubuntu:resolute AS builder

ARG DEBIAN_FRONTEND=noninteractive

WORKDIR /home

# Install node, npm, and build prerequisites needed for Theia native modules
RUN apt update && apt upgrade -y && \
    apt-get install -y \
    curl git build-essential python3 \
    libxkbfile-dev libsecret-1-dev

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get install -y nodejs && \
    npm install -g yarn

RUN git clone https://github.com/eclipse-theia/theia-ide.git && \
    cd theia-ide && \
    export NODE_OPTIONS="--max-old-space-size=4096" && \
    yarn --pure-lockfile && \
    yarn build:extensions && \
    yarn download:plugins && \
    yarn browser build

# Get uv binary directly via its official image instead of running the installer script
FROM ghcr.io/astral-sh/uv:latest AS uv-bin

# ==========================================
# Stage 2: Final Dev Container Runtime
# ==========================================
FROM ubuntu:resolute

ENV WORK_ENV=/user/local/devenv
ENV SYSTEM_FILES="${WORK_ENV}/system"
ENV SYSTEM_CONFIGS="${SYSTEM_FILES}/.config"
ENV XDG_CONFIG_HOME="${SYSTEM_CONFIGS}"

ENV THEIA_DEFAULT_PLUGINS="local-dir:/home/theia-ide/plugins"

WORKDIR /home
COPY scripts/system/ $SYSTEM_FILES

# Core runtime tools and packages
RUN apt update && apt upgrade -y && \
    apt-get install -y tmux curl

# Setup SSH folder
RUN mkdir -p /root/.ssh

# Copy uv directly from the official image stage
COPY --from=uv-bin /uv /uvx /root/.local/bin/

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - && \
    apt-get install -y nodejs && \
    npm install -g yarn

# Setup tmux environment
RUN mkdir -p /run/tmux/$(id -u) \
    && chmod 700 /run/tmux/$(id -u) \
    && chmod g+s /run/tmux \
    && if [ -f "${SYSTEM_CONFIGS}/.tmux.conf" ]; then mv "${SYSTEM_CONFIGS}/.tmux.conf" ~/.tmux.conf; fi

# Create python virtual environment using uv
RUN /root/.local/bin/uv venv "${SYSTEM_FILES}/pyenv"

# Copy the built Eclipse Theia IDE & plugins from the builder stage
COPY --from=builder /home/theia-ide /home/theia-ide

# Create a clean startup wrapper script to easily launch Theia in the background
RUN mv $SYSTEM_FILES/.config/start-theia /usr/local/bin/ && \
    chmod +x /usr/local/bin/start-theia

# Update Environment Paths
ENV PATH="${SYSTEM_FILES}:${SYSTEM_FILES}/pyenv/bin:/root/.local/bin:${PATH}"

# Expose the default port for Eclipse Theia IDE
EXPOSE 3000

# Container keeps the bash shell free for TUI workflows
CMD ["bash"]

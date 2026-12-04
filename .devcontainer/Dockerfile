FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

# Chromium für die Karma-Tests (npm run web:test, ChromeHeadless)
RUN apt-get update \
    && apt-get install -y --no-install-recommends chromium python3-pip python3-venv pipx \
    && rm -rf /var/lib/apt/lists/*

# Claude Code CLI
RUN npm install -g @anthropic-ai/claude-code

# aider (isoliert per pipx, Debian Bookworm blockiert globales pip install)
USER node
ENV PATH="/home/node/.local/bin:${PATH}"
RUN pipx install aider-chat
USER root

ENV CHROME_BIN=/usr/bin/chromium \
    NG_CLI_ANALYTICS=false

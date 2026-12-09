FROM alpine:3.25

# 1. Core CLI, Git, Security & Network Tools
RUN apk add --no-cache \
    bash curl wget git unzip tar gzip xz ca-certificates gnupg \
    neovim tmux fzf ripgrep fd bat lazygit eza zoxide jq yq tree htop btop ncdu rsync delta \
    openssh-client wireguard-tools iproute2 iputils bind-tools mtr nmap tcpdump netcat-openbsd \
    pass pinentry shadow

# 2. Non-root user 'dev' (UID 1000)
RUN adduser -D -s /bin/bash -u 1000 dev

USER dev
WORKDIR /workspace

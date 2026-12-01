# Copyright (c) 2025-2025 All rights reserved.
#
# The original source code is licensed under the Apache License 2.0.
# New features or modifications to this source code are licensed under the
# Affero General Public License 3.0 (AGPL 3.0).
#
# You may review the terms of both licenses in the LICENSE file.

# Gitspace 基础镜像
# 包含所有 IDE 共享的基础工具和配置

FROM mcr.microsoft.com/devcontainers/base:ubuntu

LABEL maintainer="Gitness Team"
LABEL description="Gitspace base image with common tools"

ENV DEBIAN_FRONTEND=noninteractive

# 支持中文字符
ENV LC_ALL=C.UTF-8
ENV LANG=C.UTF-8
ENV LANGUAGE=C.UTF-8
ENV TZ=Asia/Shanghai

RUN echo "export LC_ALL=C.UTF-8" >> ~/.bashrc && \
    echo "export LANG=C.UTF-8" >> ~/.bashrc && \
    echo "export LANGUAGE=C.UTF-8" >> ~/.bashrc && \
    . ~/.bashrc;

# 将 Ubuntu 系统仓库切换到腾讯云镜像源，保留上游的发行版和签名配置。
RUN set -e; \
    for source in /etc/apt/sources.list /etc/apt/sources.list.d/*.list /etc/apt/sources.list.d/*.sources; do \
        [ -f "$source" ] || continue; \
        sed -Ei \
            -e 's@https?://([[:alnum:]-]+\.)?(archive|security)\.ubuntu\.com/ubuntu@https://mirrors.cloud.tencent.com/ubuntu@g' \
            -e 's@https?://ports\.ubuntu\.com/ubuntu-ports@https://mirrors.cloud.tencent.com/ubuntu-ports@g' \
            "$source"; \
    done

# 安装通用基础工具
RUN apt-get update && apt-get install -y \
    # 版本控制
    git git-lfs\
    # 网络工具
    curl coreutils wget ca-certificates apt-transport-https \
    # 系统工具
    sudo procps net-tools nano iputils-ping dnsutils telnet traceroute iproute2 \
    # JSON 处理
    jq \
    # envsubst
    gettext-base \
    # 会话保持（SSH 断线后 agent 继续运行）
    tmux \
    # agent 代码搜索依赖 rg
    ripgrep fd-find \
    # 解压与压缩工具
    unzip zip xz-utils bzip2 \
    # 原生 npm 模块与脚本所需的编译和 Python 环境
    build-essential python3 python3-pip python3-venv \
    # 通过 SSH 地址克隆仓库
    openssh-client \
    # 清理
    && ln -sf "$(command -v fdfind)" /usr/local/bin/fd \
    && git lfs install \
    && update-ca-certificates \
    && git --version \
    && git lfs --version \
    && curl --version \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 安装当前最新 LTS Node.js（使用 NodeSource）
RUN curl -fsSL --retry 3 https://deb.nodesource.com/setup_lts.x -o /tmp/setup-node.sh \
    && bash /tmp/setup-node.sh \
    && rm /tmp/setup-node.sh \
    && apt-get install -y nodejs \
    && node --version \
    && npm --version \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 安装 AI CLI 工具（全局安装）
# 这些工具将在所有 IDE 镜像中可用
RUN npm install -g --prefer-online \
    @anthropic-ai/claude-code@latest \
    @openai/codex@latest \
    @trailhq/trail-code \
    && claude --version \
    && codex --version \
    && npm cache clean --force

# 安装 rtk（降低 AI CLI 读取命令输出的 token 消耗）
# 装到 /usr/local/bin：HOME 由 PVC 挂载覆盖，~/.local/bin 中的二进制不会保留
RUN curl -fsSL --retry 3 https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh -o /tmp/install-rtk.sh \
    && RTK_INSTALL_DIR=/usr/local/bin sh /tmp/install-rtk.sh \
    && rm /tmp/install-rtk.sh \
    && rtk --version

# 创建 vscode 用户（UID/GID: 1000，与 Docker 实现对齐）
RUN if ! id -u vscode > /dev/null 2>&1; then \
        groupadd -g 1000 vscode \
        && useradd -m -u 1000 -g 1000 -s /bin/bash vscode \
        && echo "vscode ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers; \
    fi

# Git 全局配置
RUN git config --system core.autocrlf input \
    && git config --system init.defaultBranch main

# 复制 bash 配置模板
COPY base/bash-config/bashrc.template /opt/bashrc.template
COPY base/bash-config/bash_profile.template /opt/bash_profile.template

# 设置 bash 配置权限
RUN chmod 644 /opt/bashrc.template /opt/bash_profile.template \
    && echo "✓ bash configuration templates ready"

# 创建标准目录结构
# 重要: 挂载点在 HOME 目录,与 Docker Gitspace 对齐
RUN mkdir -p /home/vscode/.config \
    /home/vscode/.local \
    /shared \
    /usr/local/gitspace/scripts/common \
    /usr/local/gitspace/scripts/vscode \
    && chown -R vscode:vscode /home/vscode /shared \
    && ln -s /home/vscode /workspaces

# 复制通用脚本 (现有的统一脚本)
COPY base/scripts/*.sh /usr/local/gitspace/scripts/common/

# 设置脚本执行权限
RUN chmod +x /usr/local/gitspace/scripts/common/*.sh

# 设置环境变量
ENV GITSPACE_SCRIPTS_DIR=/usr/local/gitspace/scripts
ENV PATH=$PATH:/usr/local/gitspace/scripts/common
# 禁用GRAFT STATUSLINE
ENV GRAFT_NO_STATUSLINE=1

# 切换到非 root 用户
USER vscode
WORKDIR /home/vscode

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD [ "which", "git" ]

# 默认保持运行
CMD ["sleep", "infinity"]

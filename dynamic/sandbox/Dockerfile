# 1. 选择基础镜像：我们需要一个轻量的 Linux
FROM ubuntu:24.04

# 2. 换源并安装工具：Python用于跑代码，Strace用于监控
# 这一步构建的时候会有点慢，因为要下载软件
RUN apt-get update && apt-get install -y \
    python3 \
    strace \
    && rm -rf /var/lib/apt/lists/*

# 3. 设置工作目录
WORKDIR /app

# 4. 默认命令（如果启动时不指定命令，就执行这个）
CMD ["echo", "沙箱准备就绪"]
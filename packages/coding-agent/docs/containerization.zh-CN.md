# 容器化

Pi 默认拥有当前用户的全部权限。但在某些场景下，你可能希望更严格地控制 Pi 可以写入哪些目录，以及它能够访问哪些资源。

通常有两种方案：

1. 在隔离环境中运行整个 `pi` 进程；或
2. 在宿主机运行 `pi`，将工具执行转发到隔离环境。

## 选择方案

| 方案 | 隔离范围 | 适用场景 | 说明 |
| --- | --- | --- | --- |
| Gondolin 扩展 | 内置工具和 `!` 命令 | 在宿主机保留认证信息，同时使用本地微型虚拟机隔离 | 参阅 [`examples/extensions/gondolin/`](../examples/extensions/gondolin/)。 |
| 普通 Docker | 本地容器中的整个 `pi` 进程 | 简单的本地隔离 | 提供商 API 密钥会进入容器。 |
| OpenShell | 受策略控制的沙箱中的整个 `pi` 进程 | 本地或远程托管沙箱 | 需要 OpenShell gateway。 |

扩展始终与 `pi` 进程在同一环境中运行。如果 Pi 在宿主机运行，并由扩展转发内置工具，其他自定义扩展工具仍会在宿主机执行，除非它们也主动转发操作。

## Gondolin

[Gondolin](https://github.com/earendil-works/gondolin) 是一个本地 Linux 微型虚拟机。如果希望 `pi` 在宿主机运行，同时将所有内置工具转发到虚拟机，请使用[示例扩展](../examples/extensions/gondolin)。

配置：

```bash
cp -R packages/coding-agent/examples/extensions/gondolin ~/.pi/agent/extensions/gondolin
cd ~/.pi/agent/extensions/gondolin
npm install --ignore-scripts
```

在要挂载的项目中运行：

```bash
cd /path/to/project
pi -e ~/.pi/agent/extensions/gondolin
```

该扩展把宿主机当前工作目录挂载到虚拟机的 `/workspace`，并覆盖 `read`、`write`、`edit`、`bash`、`grep`、`find` 和 `ls`。用户输入的 `!` 命令也会转发到虚拟机。对 `/workspace` 中文件的修改会直接写回宿主机。

要求：`@earendil-works/gondolin` 需要 Node.js 23.6.0 或更高版本，并需要通过系统包管理器安装 QEMU。

## 普通 Docker

如果只需要最简单的本地容器边界，可以在 Docker 中运行整个 `pi` 进程。

`Dockerfile.pi`：

```dockerfile
FROM node:24-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent

WORKDIR /workspace
ENTRYPOINT ["pi"]
```

构建并运行：

```bash
docker build -t pi-sandbox -f Dockerfile.pi .

docker run --rm -it \
  -e ANTHROPIC_API_KEY \
  -v "$PWD:/workspace" \
  -v pi-agent-home:/root/.pi/agent \
  pi-sandbox
```

`-v "$PWD:/workspace"` 会将当前目录挂载到容器内的 `/workspace`。与 Gondolin 示例一样，Docker 内对 `/workspace` 的读写会直接影响宿主机文件。

如果希望设置和会话只保留在容器环境中，请为 `/root/.pi/agent` 使用具名卷。挂载宿主机的 `~/.pi/agent` 会把宿主机认证信息和会话文件暴露给容器。

## OpenShell

需要由策略控制文件系统、进程、网络、凭据和推理访问时，可以使用 [NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview)。OpenShell 既可以通过基于 Docker、Podman 或虚拟机运行时的本地 gateway 运行沙箱，也可以使用远程 Kubernetes gateway。

每个沙箱都需要一个处于活动状态的 gateway。创建沙箱前，请先注册并选择 gateway：

```bash
openshell gateway add <gateway-url> --name <name>
openshell gateway select <name>
```

在 OpenShell 沙箱中启动 `pi`：

```bash
openshell sandbox create --name pi-sandbox --from pi -- pi
```

在该方案中，整个 `pi` 进程都运行在沙箱内。内置工具、`!` 命令和扩展工具均在 OpenShell 边界内执行。

如果使用远程 gateway，项目文件不会从宿主机绑定挂载，因此沙箱中的写入不会反映到本机。可以在沙箱内克隆仓库，也可以使用 OpenShell 文件传输命令：

```bash
openshell sandbox upload pi-sandbox ./repo /workspace
openshell sandbox download pi-sandbox /workspace/repo ./repo-out
```

OpenShell 提供商可以将原始模型 API 密钥保留在沙箱之外。配置推理路由后，沙箱内的代码可请求 `https://inference.local`，由 gateway 在上游注入相应的提供商凭据。如果希望模型流量走这条路由，请将 Pi 配置为使用对应的 OpenAI 兼容或 Anthropic 兼容端点。

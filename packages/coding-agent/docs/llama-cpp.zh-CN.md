# llama.cpp

Pi 支持 [llama.cpp](https://github.com/ggml-org/llama.cpp) 路由服务器。路由器可以发现多个 GGUF 模型，并按需加载或卸载。

请使用支持路由功能的新版 llama.cpp。可以按照[构建说明](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)自行构建，也可以安装适合当前平台的[预编译版本](https://github.com/ggml-org/llama.cpp/releases)。

## 启动路由器

启动 `llama-server` 时不要传入 `--model` 或 `-m`。指定模型会启动单模型模式，而不是路由模式。

```bash
llama-server \
  --models-dir ~/models \
  --no-models-autoload \
  --jinja \
  --host 127.0.0.1 \
  --port 8080 \
  -ngl 999 \
  -c 32768
```

重要选项：

- `--models-dir ~/models`：发现本地 GGUF 文件。
- `--no-models-autoload`：不自动加载模型，只通过 `/llama` 显式加载。
- `--jinja`：启用兼容的对话模板和工具调用。
- `-ngl 999`：尽可能多地将模型层卸载到 GPU。
- `-c 32768`：为每个已加载模型设置上下文窗口。省略后使用模型原生上下文，可能需要多得多的内存。

单文件模型可直接放在模型目录中。多模态模型和多分片模型应分别放在独立子目录：

```text
~/models/
├── llama-3.2-1b-Q4_K_M.gguf
├── gemma-3-4b-it-Q4_K_M/
│   ├── gemma-3-4b-it-Q4_K_M.gguf
│   └── mmproj-F16.gguf
└── large-model-Q4_K_M/
    ├── large-model-Q4_K_M-00001-of-00003.gguf
    ├── large-model-Q4_K_M-00002-of-00003.gguf
    └── large-model-Q4_K_M-00003-of-00003.gguf
```

手动加入文件后请重启路由器。每个模型的上下文大小和其他选项可通过 [llama.cpp 模型预设](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md#model-presets)配置。

## 配置 Pi

启动 Pi 并配置提供商：

```text
/login llama.cpp
```

输入路由器 URL 和可选的 API 密钥。默认 URL 为 `http://127.0.0.1:8080`。

如果路由器使用 `--no-models-autoload` 启动，`/login llama.cpp` 只会保存连接信息。请先运行 `/llama` 加载模型，再用 `/model` 为当前会话选择已加载的模型。

也可以通过环境变量配置同样的内容，无需运行 `/login`：

```bash
export LLAMA_BASE_URL=http://127.0.0.1:8080
export LLAMA_API_KEY=optional-secret
pi
```

如果服务器启用了 API 密钥，启动 `llama-server` 时应传入匹配的 `--api-key`。只允许本机访问时，请保留 `--host 127.0.0.1`。

## 管理模型

运行：

```text
/llama
```

- 选择尚未加载的模型可将其加载。
- 选择已经加载的模型可将其卸载。
- 选择 **Download model…**，搜索 Hugging Face，然后选择仓库和量化版本。也可以直接输入完整的 `owner/repository[:quant]`。
- 加载或下载时按 Escape，可在确认后取消。

Hugging Face 搜索会优先使用 `HF_TOKEN`，然后依次检查 `$HF_TOKEN_PATH`、`$HF_HOME/token`、`$XDG_CACHE_HOME/huggingface/token` 和 `~/.cache/huggingface/token`。未认证时也能搜索，但速率限制更低。下载受限仓库前，Pi 会发出警告并提供访问权限页面的链接。实际下载由 llama.cpp 服务器执行，因此所选仓库需要授权时，其进程也必须能读取 `HF_TOKEN`。

如果已经加载了其他模型，Pi 会询问先卸载它们还是继续保留。Pi 不会静默卸载模型，也绝不会删除模型文件。路由器可能由其他客户端共享，所以 `/llama` 始终显示路由器的当前真实状态。

只有已加载的模型会出现在 `/model` 中。加载模型后，运行 `/model` 为当前 Pi 会话选中它。

如果路由器断开连接，`/llama` 会显示 **Retry** 和 **Close**。选择 Retry 会重新连接并刷新模型状态，但不会重放中断的操作。

## 故障排查

检查路由器是否可访问：

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/models
```

- **`/llama` 中没有模型：** 检查 `--models-dir` 和目录结构，然后重启路由器。
- **`/model` 中找不到模型：** 先通过 `/llama` 加载。
- **加载失败或内存占用过高：** 调低 `-c`，或卸载其他模型。
- **服务器未处于路由模式：** 启动时不要使用 `--model`、`-m` 或 `-hf`。

# Windows 原生预构建

在仓库根目录构建两种 Windows 架构：

```sh
npm --prefix packages/tui run build:native:win32
```

在 Windows 上，构建使用 Visual Studio 的 Microsoft C++ Build Tools。`build.mjs` 会定位 `VsDevCmd.bat`，分别初始化 `amd64` 和 `arm64` 开发环境，再用 `cl.exe`/`link.exe` 构建附加组件。

请安装“使用 C++ 的桌面开发”工作负载，或至少安装 MSVC 工具集和 Windows SDK 组件。无需 Node 头文件；附加组件会从宿主进程解析 N-API 符号。

从非 Windows 主机交叉构建，或使用自定义 Windows 工具链时，设置 `PI_TUI_WIN32_TOOLCHAIN=mingw`，并提供兼容 MinGW 的编译器：

```sh
PI_TUI_WIN32_TOOLCHAIN=mingw \
CC_X64=/path/to/x86_64-w64-mingw32-gcc \
CC_ARM64=/path/to/aarch64-w64-mingw32-gcc \
npm --prefix packages/tui run build:native:win32
```

该附加组件有意避开 C 运行时，只链接 `kernel32`。

# Darwin 原生预构建

在仓库根目录构建两种 macOS 架构：

```sh
npm --prefix packages/tui run build:native:darwin
```

构建分别以 macOS 11.0 和 macOS 10.15 作为 arm64 与 x86_64 的最低部署目标。在 macOS 上，`build.sh` 通过 `xcrun` 查找 Apple clang 和当前 macOS SDK。Intel 与 Apple Silicon 主机都能生成两种架构的产物。

非 macOS 主机需要完整的 Darwin 交叉工具链，包括 macOS SDK 和 Mach-O 链接器。例如，可通过 `CC` 与 `SDKROOT` 选择 osxcross 安装：

```sh
CC=/path/to/osxcross/clang SDKROOT=/path/to/MacOSX.sdk \
  npm --prefix packages/tui run build:native:darwin
```

必须按照 Apple 许可证获取并使用 SDK。普通 Linux 或 Windows clang 不够，因为该附加组件会包含并链接 CoreGraphics。

这里不使用 Zig，因为它不提供 Apple SDK 或 CoreGraphics 框架桩。因此，它无法让构建摆脱 SDK 依赖；其 clang 驱动目前也不能直接替代 Apple clang 来完成这套 Mach-O bundle 构建。

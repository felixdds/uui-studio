# UUI Studio 发行说明

## Windows AI 最小修改保护 · 2026-12-14

- Studio 可从界面实际读数追溯到外部模块、动态字段、嵌套状态和异步回调，限制 AI 修改与结果无关的代码。
- 对已支持的本地记录读写，Windows 验证器可以通过记录指纹衔接关闭前与重开后的进程。每次观察独立确定追踪截止点，排除之后才发生的写入。
- 内置 OpenAI 在两个 Windows 工程中分别修正保存的计数和异步重量换算，每次获批后只改一个符号或数字。复验 10 项通过，另用真实轨迹回放拦截 5 项无关修改。
- 当前 Alpha 只覆盖已验证的存储模式和异步调度。移动端验收继续暂停。Windows x64 构建 0.2.0-alpha.1-1797282411。

[Windows 安装包、便携 ZIP 和 SHA-256](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261214.qa064) · [AI 接口参考（英文）](docs/en/ai-workspace-tools.md) · [交互测试接口](docs/ai-interaction-pilot.md)

## Windows 响应式断点验收 · 2026-12-14

- 内置 AI 通过 `uui_get_contracts` 的 `authoring.responsive` 读取显式断点格式、支持的覆盖属性和优先级。断点包含端点，以直属父容器的可用内容宽度为准。
- Windows Website 验证新增 `uui_test_app` 的 `resize` 动作，可在同一个 Edge 页面内调宽。回执提供 `layout.usableWidth`，截图记录拍摄时的实际视口，常规桌面和窄屏双视口仍可使用。
- Relay North 实测中，内置 OpenAI 根据英文视觉要求自行查规则，经审批后保存并复验。Windows 通过 63 项断言，模型收到六张真实画面。说明文字在 699 和 700 px 显示，在 701 px 隐藏，缩回后恢复。另一个独立网站也通过同页调宽测试。
- Windows x64 构建 `0.2.0-alpha.1-1797264654`。移动设备验收继续暂停。

[Windows 安装包、便携 ZIP 和 SHA-256](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261214.qa046) · [AI 接口参考（英文）](docs/en/ai-workspace-tools.md) · [交互测试接口](docs/ai-interaction-pilot.md)

## Studio 打包器修复 · 2026-12-13

- Studio 打包器会自动从 Windows 安装包和便携 ZIP 排除工程本机的 AI 对话、审批与运行记录，以及本机保存的 AI 凭据。随包示例源码仍可编辑。
- 使用包含 15 个本机 AI 记录文件的五个真实示例实测。源记录哈希保持一致，便携 ZIP 解压和全新安装均符合相同的 2,809 文件载荷清单。6 项打包测试和完整的 44 项产品契约检查通过。
- Windows x64 构建 `0.2.0-alpha.1-1797182230`。

[Windows 安装包、便携 ZIP 和 SHA-256 校验值](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261213.qa037)

## Windows 稳定性更新 · 2026-12-13

- 修复 Studio 工具栏自动尺寸反馈引起的 ResizeObserver 错误连续刷新，以及 Relay North 在 Studio 内嵌窄屏预览中的文字裁切。
- Website 实时预览和 AI 验证使用各自的输出目录，静态导出可以独立操作。Windows APP 每次运行使用独立载荷，旧构建目录被占用时可在新目录发布构建结果。
- Windows APP 打包启动失败时，内置 AI 可获得错误原文、可用堆栈和证据目录。验证器能通过 WebView2 的指针输入操作原生复选框。保存、构建或运行成功后，Studio 标题栏恢复正常，历史错误仍可在诊断中查阅。
- Windows 实测覆盖首次安装、快捷方式启动、打开旧工程、构建和运行 APP，以及升级后保留工程与设置。Relay North 在已有导出被占用时通过了内置 AI 审批、Edge 测试和本地预览。44 项产品契约通过，移动端验收暂停。

[Windows x64 安装包、便携 ZIP 和 SHA-256 校验值](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261213)

## Website Builder Alpha · 2026-12-12

- [UUI Studio 官网](https://uuistudio.com/) 全面改版，使用正式 Logo 和浏览器标签图标。首屏的四张真实截图覆盖工作区、FieldKit Desk、计划审批与测试记录，页面另有明确标注的流程模拟。改版由内置 AI 完成编排与保存，用户在 Studio 内审批，导出后通过外部主机发布。
- Windows 构建支持 AI 对 Website 进行真实浏览器测试和预览。`uui_test_app` 在 Edge 的 1280×900 和 390×844 视口测试已保存的网站，同一修订通过后可由 `uui_run_app` 打开本地预览。
- [AI 工具参考（English）](docs/en/ai-workspace-tools.md) 列出当前 18 个函数、必填参数与审批边界，包括工程读取、素材选择与导入、保存、测试、预览和撤回。
- 官网加入正式 Logo 后通过 60 项 Edge 检查，两个尺寸均经过视觉检查，并在公网验证了截图切换和流程模拟。Windows 构建通过 44 项产品契约。
- 已知问题。Studio 设计器打开此 Website 工程时可能反复记录同一条 ResizeObserver 通知，使底部错误计数持续增加。

[Windows 安装包、便携包、网站导出包及 SHA-256 校验值](https://github.com/felixdds/uui-studio/releases/tag/v0.2.0-alpha.1.20261212)

## UUI Studio 0.2.0-alpha.1

这是一次底层架构迁移与跨平台构建验证的预发行。Studio 继续提供原有可视化设计和 AI 协作工作流。UCM 工程数据以 JSON 保存，生成的 APP 只带工程所需的运行代码和资源。

- Windows：独立安装包与便携 ZIP 已在隔离目录启动验证，两者均核对了中英文离线帮助。
- Android：此前已验证同一工程能生成并运行 Android ARM64 APP。本轮没有新增 Android 真机或最低环境验收。
- Windows 如提示未知发布者，请核对本页的 SHA-256 校验值。安装包可独立使用。

This prerelease validates the underlying UCM migration and cross-platform build architecture. Studio preserves its visual design and AI collaboration workflows. UCM projects use JSON, and built applications include the runtime code and resources their projects need.

- Windows: the installer and portable ZIP were launched from isolated locations. English and Simplified Chinese offline Help loaded in both.
- Android: earlier Windows/Android build and Android ARM64 runtime validation demonstrated cross-platform feasibility. This release adds no new Android device or minimum-environment validation.
- The Windows installer is self-contained. If Windows reports an unknown publisher, verify the SHA-256 checksums below.

[0.1 historical release](https://github.com/felixdds/uui-studio/releases/tag/v0.1.0-preview.20261111-motion-android.1)

~~~text
e494a2afe1f55680bda1ea047dbe6d73c6f1775740f65713c5e3384fef0e8055  UUI-Studio-0.2.0-alpha.1-Windows-Setup.exe
479517354bf72425900c28959f6e7bcf075ac581bf77841ef962ef3ddd00d27a  UUI-Studio-0.2.0-alpha.1-Windows.zip
~~~

## 修复更新 / Corrected Windows packages

- 修复安装版 Run APP 缺少构建输入的问题，并验证了 BMI 的构建、启动、计算和 Reset。
- 修复 Primary 按钮文字误用禁用颜色的问题。
- Fixed missing build input in installed Studio and verified BMI build, launch, calculation, and reset. Restored Primary button text contrast.

# Studio AI 的 APP 与 Website 交互测试

`uui_test_app` 在通过原生审批、核对工程修订并取得单次工具授权后，按 `project.uui` 的工程类型执行。Application 构建并启动真实 Windows APP，在 WebView 中测试。Website 构建静态网站，在本机 Microsoft Edge 的隔离浏览器会话中测试。默认将同组步骤分别在 1280×900 和 390×844 CSS 像素执行。

Website 回执 `target` 为 `website`。默认 `viewports` 按桌面到窄屏排列，原地缩放测试以 `resizeInPlace` 标明单页会话。回执包含断言、错误、截图及实际视口的 `width`、`height`、`scrollWidth`、`title`。比较 `scrollWidth` 与 `width` 可判断页面是否横向溢出。外站链接目的地由人审核，自动测试留在本地页面。`uui_run_app` 要求当前源文件与输出仍匹配通过测试的 Website，再打开本地预览，远端部署是独立操作。

视觉检查在原生计划中声明 `scope.renderImages: true`。分段审批还需在负责视觉检查的阶段声明同一字段。审批将明确提示把隔离测试中的真实渲染画面发给当前 AI 连接。获批后，Studio 依据本次运行 ID 和文件摘要验证截图，接续发送原生图像消息。回执 `renderEvidence` 记录修订、可用画面和视口。每张自动传送的 PNG 上限为 2 MiB，保留最近两次视觉测试图像供模型比较。未批准的图像仅保存在本地。DeepSeek 和 Custom 暂无自动测试图像传送。已初始化的测试在点按或断言失败后也尝试截图，原错误与通过状态仍单独报告。建议先做观察步骤取得干净首页图，再做交互检查，修复后按相同视口重新测试。

## 步骤

将 1–80 个步骤组成数组并编码为 steps JSON 字符串。每步有 action，断言成对指定 observe 和 expected。click、type、select、reveal 或 resize 可以只执行动作，每次运行至少需要一个断言。observe 和 target 使用项目内的公开组件名。

| action | 额外字段 | 实际行为 |
| --- | --- | --- |
| observe | 无 | 只观察目标 |
| click | target | 对按钮或 CheckBox 的原生控件发出真实指针按下和释放。可用业务状态变化验证复选框的 OnChange |
| type | target、text | 点击 InputBox 或 TextArea、检查焦点、全选、输入 UTF-8 文本，然后 Tab 提交；空串清空 |
| select | target、option | 点击 ComboBox 展开，再点击当前已呈现且匹配的唯一选项。option 是精确显示文案 |
| reveal | target | 将当前页面上的已渲染组件滚动到视口中，可标记 capture:true 保存实图。此动作不必点击、聚焦或切页 |
| reopen | observe、expected | 仅 Windows APP，每轮最多一次。正常关闭测试进程，用同一轮隔离数据重新启动同一修订，再执行断言 |
| resize | width、height | 仅 Windows Website。宽度为 240–1920、高度为 240–1200 的整数 CSS 像素。包含此动作的测试从一个 1280×900 Edge 视口开始，原地改变同一页面的尺寸。 |

type 最大 4096 UTF-8 字节，option 最大 1024 字节。测试数据请用合成夹具。选择工具拒绝缺失、重名、禁用、不可见或被遮挡的选项。未纳入支持的控件使用独立人工测试。

每次测试都会尝试保留终帧。可用 capture:true 在步骤完成后再截图，APP 最多标记两步，Website 最多标记一步。默认 Website 模式在两个视口各拍一次。原地缩放模式拍摄同一页面，检查点保留当时的实际视口。captures 与 renderEvidence 附带步骤信息。中途失败时已经取得的检查点仍保留，终帧记录最后完成的步骤数。截图与断言各有结果。

Windows 测试回执的 dataIsolation 明确说明 uui.data.localRecords 起始于空的本轮目录，reopen 复用该目录，下一次调用另建新目录。该保证只覆盖 APP 原生本地记录。集成或普通窗口的真实用户数据不用于测试。一次调用可在重开前写入虚构记录并在重开后验证仍在。

单个授权任务最多三轮初始化成功的实际测试。实测中的点击、断言失败照常计入。参数验证、构建和浏览器或 APP 初始化前失败不占这三次，但仍受任务总工具调用数限制。testBudget 报告占用和上限。未保存修订或过期审批不能由重试取得运行资格。

Windows 打包 APP 未通过启动验收时，失败回执包括阶段、证据目录和本轮可用的原始错误与堆栈。自动返回的日志摘录有大小和条数限制，完整本地证据保存在回执所指的目录。打包之后的独立交互测试失败时，可查看回执的 diagnostics 字段。

## 观察

| property | expected | 观察内容 |
| --- | --- | --- |
| text 或省略 | 字符串 | 观察 Caption/Text/Value。RichText 的 Toolbar 为 display 时，读取浏览器绘制的文字，可核对链接文案 |
| value | 字符串 | 当前控件值 |
| visible | 布尔值 | 控件有浏览器布局盒，CSS visibility 为 visible，且不在 hidden 子树 |
| disabled | 布尔值 | 控件有效的原生禁用、ARIA 禁用或 inert 状态 |
| layout | 指标上下限对象 | 浏览器视口坐标，CSS 像素。支持 left/top/right/bottom/width/height，以及容器的 usableWidth，即 clientWidth 减水平内边距 |

例如：
{ "action":"type", "target":"Entry", "text":"测试", "observe":"Entry", "property":"value", "expected":"测试" }
{ "action":"select", "target":"Choice", "option":"Second", "observe":"Choice", "property":"value", "expected":"Second" }
{ "action":"observe", "observe":"Entry", "property":"layout", "expected":{"height":{"min":36,"max":60},"left":{"min":0}} }

布局范围闭区间，每项至少一个 min 或 max。坐标基于当前 APP 的 WebView，不能用来推定真实 Windows 外框或其他 DPI 下的布局。Rust 执行类型校验、限量重试和断言。结果记录实际值、期望值、是否通过、错误、可用截图、运行 ID 和可用服务观测。执行失败停止后续动作。未经授权的参数变动拒绝执行。驱动只支持固定动作，不接受模型提供的表达式、选择器或脚本。

验证显式响应式断点时，先用 resize 调整浏览器大小，随后以 layout.usableWidth 核对被测组件的直属容器宽度，以 visible 核对被测组件。断点是包含端点的容器可用宽度。规则格式、覆盖字段和优先级由 uui_get_contracts 的 authoring.responsive 返回。

## 原生目录选择的证据

Windows 原生文件夹对话框在 WebView 外。请在独立示例中真实打开它、取消，再打开并选择一个目录确认。分别记录对话框标题、操作、APP 实际 outcome 和可用截图。手工记录使用 source 区分桌面观察与 WebView 自动结果，不进入自动测试资格，也不伪造读取路径、后台识别或业务结果。

# Studio AI 的 APP 与 Website 交互测试

## Windows 启动故障与修复范围

对已有工程先审批空编辑范围的诊断计划，在未改动的版本复现。若本任务的原生启动失败报告能定位当前 Form 已注册的处理器，首次修复计划里的 handlers 只能包含错误堆栈中匹配的名称。超范围的计划在显示审批前退回模型重拟，不能取得写入权限。通过其他页面验证功能不需要把这些页面的处理器列入修改范围。实际进入页面测试后再根据新证据提出后续工作。无可匹配堆栈时，已实际运行的 Windows 诊断可使用下述交互证据。此限制不推断同一处理器内每行代码的业务必要性。

### 无启动堆栈时的业务逻辑修复

先以空编辑范围批准诊断。只操作能复现问题的控件并核对读数。即使按旧错误值作断言得到通过，也仅证明故障能复现。Rust 从本任务原生回执中取得已执行的步骤边界，用已授权的 click、type、select 目标匹配当前 Form 的直接事件绑定，并核实脚本里存在相应注册。执行动作成功而内联断言失败时保留该动作，未执行的后续步骤不提供依据。

有匹配依据时，每份修复计划最多申请一个匹配处理器。需要其他处理器时另行诊断并重新审批。没有直接绑定、只有观察、未实际进入测试、间接调用或无法解析时，不从这些信息推定写入权，仍执行常规审批检查。诊断检查只缩小范围，不自动授权。通过业务测试不证明每一行改动都必要，仍应审核差异。启动和业务诊断均不改变原来的修订校验、工具授权与次数限制。

步骤使用真实工程的公开组件名。下例演示 steps 序列化前的内容。选择动作的字段是 option，输入动作的字段是 text。页签、列表行和单选项都通过所属组件选择，不把显示文字当作独立组件名。

```json
[
  {"action":"select","target":"Pages","option":"Details"},
  {"action":"type","target":"Amount","text":"12"},
  {"action":"observe","observe":"Submit","property":"disabled","expected":false}
]
```

`uui_test_app` 在通过原生审批、核对工程修订并取得单次工具授权后，按 `project.uui` 的工程类型执行。Application 构建并启动真实 Windows APP，在 WebView 中测试。Website 构建静态网站，在本机 Microsoft Edge 的隔离浏览器会话中测试。默认将同组步骤分别在 1280×900 和 390×844 CSS 像素执行。

Website 回执 `target` 为 `website`。默认 `viewports` 按桌面到窄屏排列，原地缩放测试以 `resizeInPlace` 标明单页会话。回执包含断言、错误、截图及实际视口的 `width`、`height`、`scrollWidth`、`title`。比较 `scrollWidth` 与 `width` 可判断页面是否横向溢出。外站链接目的地由人审核，自动测试留在本地页面。`uui_run_app` 要求当前源文件与输出仍匹配通过测试的 Website，再打开本地预览，远端部署是独立操作。

视觉检查在原生计划中声明 `scope.renderImages: true`。分段审批还需在负责视觉检查的阶段声明同一字段。审批将明确提示把隔离测试中的真实渲染画面发给当前 AI 连接。获批后，Studio 依据本次运行 ID 和文件摘要验证截图，接续发送原生图像消息。回执 `renderEvidence` 记录修订、可用画面和视口。每张自动传送的 PNG 上限为 2 MiB，保留最近两次视觉测试图像供模型比较。未批准的图像仅保存在本地。DeepSeek 和 Custom 暂无自动测试图像传送。已初始化的测试在点按或断言失败后也尝试截图，原错误与通过状态仍单独报告。建议先做观察步骤取得干净首页图，再做交互检查，修复后按相同视口重新测试。

## 步骤

将 1–80 个步骤组成数组并编码为 steps JSON 字符串。每步有 action，断言成对指定 observe 和 expected。click、type、select、reveal 或 resize 可以只执行动作，每次运行至少需要一个断言。observe 和 target 使用项目内的公开组件名。

| action | 额外字段 | 实际行为 |
| --- | --- | --- |
| observe | 无 | 只观察目标 |
| click | target | 对按钮或 CheckBox 的原生控件发出真实指针按下和释放。可用业务状态变化验证复选框的 OnChange |
| type | target、text | Windows APP 点击 InputBox、NumberBox 或 TextArea、检查焦点、全选、输入 UTF-8 文本，然后 Tab 提交；空串清空 |
| select | target、option | Windows APP 可选 ComboBox 下拉项、Panel 直属页签、RadioGroup 选项或 ListBox 行正文。target 是所属组件公开名，option 是唯一、精确的当前语言显示文案。使用真实指针，隐藏、禁用或被遮挡的目标无法点击。 |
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
| text 或省略 | 字符串 | Windows APP 的 Button、Checkbox、Label 优先读取当前语言的渲染文字。其余读取 Caption/Text/Value。RichText 的 Toolbar 为 display 时读取浏览器绘制的文字，可核对链接文案 |
| value | 字符串 | Windows ComboBox 读取输入框当前显示的字符串。选择后按当前语言的显示文案精确匹配，区分大小写。内部 SelectedValue 和索引不能代替显示文案。可编辑时按当前输入文字核对。 |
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

### Windows 交互诊断后的最小修复

只读诊断通过 uui_test_app 的实际输入定位活动 Form 事件。Windows 测试适配器在独立的 WebView2 验证会话内用 CDP Debugger 捕获命名注册函数的调用栈，包括异步父栈。按输入步骤保留模块路径、函数名称和 async 标记，调试记录由适配器产生，不接受模型填写。审计字段 invocations 中每行独立，第一帧为被调用方。executedRoots 列出命中直接绑定的实际入口。

repairHandlers 保留已执行输入对应的直接绑定。增加间接目标时，要求当前 Form 的注册函数与入口位于同一条调用链，且同一步确实命中过该入口。中间可经过 scripts 下其他模块、Promise 或定时器。单独监听器、同名外部模块函数、只在源码出现的未运行分支均不因此获得权限。无法取得调用栈时不自动扩大间接修复范围。跨模块跟踪不授予任意脚本写权限，符合下述窄范围的算术导出可用 moduleToken，其他未开放编辑的模块应报告缺口。异步记录受测试会话时长、浏览器保留的父栈、步次及记录上限约束。调用关系本身不能证明业务结果正确。

先在一次未修改版本的测试中复现所有报告的方向，再提出最小修复。申请一个有证据的处理器，或同时申请两个分别实际触发的输入处理器。对成对换算，把两项 handler 操作放在同一次 uui_apply_changes 中。每项仍传完整正文。保留原有排版、注释和其他语句，使用原输入及新输入复验每个方向。

原生层对照首次诊断脚本与完整候选，允许单个词法单元替换、相邻算术运算符和数值的更正，或两个已触发入口各一处成对逆运算或相同常量替换。额外改动返回 REPAIR_SCOPE。此检查限制改动形状，无法证明业务意图。更广修改应停止并说明原因，另行明确范围供用户审阅。

### Windows 业务模块算术修复

在未更改的 Windows APP 中以空编辑范围执行 uui_test_app。若测试观察的组件由当前 Form 处理器直接写入 Caption、Text 或 Value，且调用栈记录了该处理器直接调用的具名导出，Studio 会检查赋值右侧的结果来源。支持直接调用、括号、嵌套赋值、字符串前缀和 Math.round。旁路记录、未使用返回值的调用及仅在同一时段执行的函数不会凭此获得模块编辑权限。匹配时修复处理器候选也收窄到上述赋值的所有者。

测试回执 moduleEvidence 给出 path、function、handler、observed、operator、operand、source、hash。仅覆盖 scripts 目录一级、文件名为 ASCII 字母数字下划线或连字符、最多 16000 字节的 JS 文件。每次最多六个候选。简单返回支持 export function 最后一条语句直接返回标识符与数值字面量的加减乘除。分支和间接状态传递的条件见下文。结合用户要求和实际读数判断应改何处。若缺少证据，先补测，不能在 Form 里绕开模块错误。

在 uui_propose_plan 的 scope 中提交精确替换，例如

```json
{"components":[],"handlers":[],"bindings":[],"projectChanges":[{"kind":"moduleToken","path":"scripts/pricing.js","function":"subtotal","from":"3","to":"2"}]}
```

批准后将 projectChanges 数组原样编码为 uui_apply_changes.operations，使用最新 expectedRevision 和唯一 operationId。仅可替换一个同类词法单元，不能混入其他操作。模块哈希和批准输入参与过期检查，保存复用原子项目写入。Form revision 本身不代表外部文件内容，保存后必须重新测试。项目级批次不支持自动回退。此规则限制改动位置，不能证明所选新数值符合业务需要。
### Windows 分支和间接状态修复

先用只读诊断复现相关输入并检查显示字段。带跟踪的 checks.inputStep 是实际输入的零基步骤编号。验证器按输入记录执行顺序。对于分行书写的嵌套 if/else 返回，按实际命中的算式行定位。对于直接读取 context.state 字段的组件赋值，从读取点向前寻找该字段最后一次写入；若为另一个字段的复制，则仅在复制前继续查找来源。复制后对原字段的写入不参与这次结果。此基础路径在单步内回查。跨输入扩展见下节，保存后仍需实际运行。

moduleEvidence 中 resultPath 按从显示值回查到算式的顺序列出位置。若出现 line，必须将同一个从 1 开始的整数行号放入 scope.projectChanges 和执行操作，不能省略或改用相同文本的另一行。例如：

```json
{"kind":"moduleToken","path":"scripts/pricing.js","function":"subtotal","line":17,"from":"3","to":"2"}
```

行号用于核对诊断位置。真正替换的字节范围由原生语法树决定。仅支持独立成行的返回或简单字段赋值、静态字段名和标识符与数字的算式。不能推断任意循环、别名或未采集到的路径。断点或执行记录达到上限时，不依据不完整记录扩大编辑范围。原有简单返回操作保持原格式。

### Windows 跨输入传值和动态字段

在同一次只读 uui_test_app 中，按用户实际顺序重现写入和后续读取，检查最终显示字段。不要把不同测试、不同窗口或重开前后的状态拼接起来。Windows 适配器在已加载模块的断点处核对 context.state 对象身份，并解析 context.state[key] 中简单标识符对应的字符串或数值。跟踪记录使用本次验证内的对象与字段编号，不把运行时键值作为新增字段发送给模型。脚本中的变量名不用于判断两个动态键相等。

moduleEvidence.handler 是写入值的处理器，reader 是显示结果的处理器。observedStep 和 resultPath 中的 inputStep 为从零开始的输入步骤编号；line 仍为从一开始的模块行号。回查按输入编号和步内执行顺序进行，只追踪读取前同一对象同一字段的最后一次有效写入。动态键无法确认、状态对象不匹配或遇到无法判明的相关写入时，不从较早步骤推断该位置。审批和执行沿用 moduleToken 的精确行号，保存后重新走完原输入顺序，增加另一组输入复验。

仅支持能取得实际跟踪的简单字段与算术赋值。复杂键和嵌套对象见下节。未捕获的写入、跨会话及异步竞争不在此保证之内。

### Windows 嵌套状态与修复参数

moduleEvidence.operationTemplates 给出运算符及数值两个备选操作。先根据用户需求和实际断言判断要改哪一个。完整复制其中一项，只填 to。数字仍用字符串，运算符只用一个字符。不能填写算式、整条赋值或代码段。未经填写的模板本身不能获批。把这一项作为 scope.projectChanges 唯一成员，获批后原样用于 uui_apply_changes.operations。模板不授权、不选择答案，也不改变单处替换限制。

验证器从实际执行的字段路径提取对象和末级键。支持普通嵌套属性、数组索引、字符串拼接、模板字符串及部分条件和算术表达式。只解析受限的数据表达式，不运行项目提供的函数调用或赋值。使用调试会话内的对象编号 objectId 和字段编号 fieldId 成对核对。跨对象复制在读取和写入时分别识别所属对象，复制之后的源字段变化不能追溯为复制值的来源。表达式无法安全取得时，不用字符串相似度代替证据。未覆盖任意函数生成的键、对象代理、深层动态别名及未采集写入。

### Windows APP 重开和异步取值

在同一次隔离 uui_test_app 中先操作并确认保存，再使用一次 reopen，随后通过实际界面读取已存记录。新进程与原进程的对象编号分属不同会话。验证器在前一进程结束前收集跟踪，只有确认原写入和新进程读取对应同一条记录时才跨会话回查。resultPath 内的 via 为 localRecords，savedStep 与 restoredStep 分别对应原写入和新进程读取。两边会话内的对象编号不能直接比较。

当前支持独立行的 localRecords.create 创建单个标量字段，来源为 context.state 的简单属性，随后保存返回的 id。重开后通过 list 取首条记录并在下一行将 value 的字段赋给状态。适配器以集合、记录 ID、字段及标量值的摘要核对，不把标量值或原始 ID 作为新增跟踪字段发送。没有确认证据时不授权跨会话修改。未覆盖自动启动回填、任意更新删除、多个字段或数据库事务。

异步回调按实际执行顺序记录。每次观察时冻结当时的跟踪长度 traceLimit，回查不能使用该观察之后才发生的显示更新。对于状态复制，只看复制之前的有效写入。请在等待最终显示后断言，改变输入并复验；不以请求发出顺序或最后完成顺序判断结果来源。单次测试无法证明所有调度顺序。

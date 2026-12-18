---
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2517'
ht-degree: 2%
---
# 屏幕快照清单

使用浏览器自动化捕获这些状态
[屏幕截图.md](screenshots.md)。 Select与文章相关的检查点；
此清单未授权资源创建、生成、审批或
部署。

原始捕获停留在`docs-captures/<run-id>/`中。 仅发布以视觉方式审核的内容，
在`help/assets/`下清理的PNG。 在以下情况下，保持文件名处于稳定状态：
正在刷新图像。

## 创建您的应用程序

文章： `/help/guides/create-app.md`

输出目录： `help/assets/guide-infrastructure/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `create-options.png` | 欢迎页面标头，带有&#x200B;**创建LLM应用程序**&#x200B;和&#x200B;**在游乐场尝试**&#x200B;及其说明；蒙版问候语；两个按钮上的标注 | 欢迎页面 — 创建LLM应用程序并在游乐场中尝试 |
| `playground-app-details.png` | 游乐场&#x200B;**应用程序详细信息**&#x200B;对话框：夹具名称、公共网站、选定的AEM程序和AEM环境（值被掩盖）以及经理注释；标注&#x200B;**谁可以管理此应用程序？**。 以后放弃 | 使用AEM程序和环境创建您的LLM应用程序 — 游乐场应用程序详细信息 |
| `playground-home.png` | 设置后的游乐场应用程序页面：您的启动路径、测试环境、生成的操作信息卡、部署。 测试环境URL已屏蔽；在复制URL上标注、管理操作、部署 | 游乐场应用程序页面 — 测试链接、生成的操作和部署 |
| `playground-repository-access.png` | 设置>常规：存储库（名称被掩盖）和存储库访问权限，并列出邀请行；未发送邀请 | 应用程序设置 — 存储库访问权限 |
| `action-repository.png` | 已选择Cloud Manager项目和存储库，**已验证存储库** （已裁剪向导标头） | 操作基础设施设置 — 已选择Cloud Manager项目和存储库 |
| `widget-source.png` | 手动包含&#x200B;**Select小组件存储库的小组件源** （Cloud Manager EDS标记为即将推出；向导标题已裁切） | 构件基础设施设置 — 构件源 |
| `widget-repository.png` | 非GitHub构件存储库已验证，**Edge Delivery Services站点**&#x200B;注释 | 构件基础设施设置 — 已验证构件存储库及其链接的EDS站点 |
| `settings-repositories.png` | 设置>包含Cloud Manager存储库信息卡和链接站点的存储库 | 应用程序设置 — “存储库”部分 |

上次捕获`playground-app-details.png`： 2026-12-18，Stage Unified中的本地UI（`main`位于9c1ccb1）
Shell、Frescopa夹具值在未保存的向导中被放弃。 也由
`/help/guides/permissions.md`. 尚未在生产环境中验证。 **检查网站**&#x200B;控件已删除
从UI (b3c3251)中删除标记，不再对其进行记录。

上次捕获`create-options.png`、`playground-home.png`和
`playground-repository-access.png`： 2026-11-26，Stage Unified中的本地UI （`main`位于cd2e7ba）
Shell (`experience-stage.adobe.com`)，Frescopa游乐场设备应用程序。 尚未在生产环境中验证。
未捕获： Playground设置进度页面（需要创建应用程序）和自己的存储库
**应用详细信息**&#x200B;步骤（需要存储库验证）。

早期捕获，旧的四步向导标头从`action-repository.png`和
`widget-source.png`于2026-11-26：
2026-11-13，赛段
(`experience-stage.adobe.com/llm-apps`)、GitLab操作和带有带来的Widget存储库
自己的Git。 程序、存储库、站点和源值被遮罩；红色轮廓是标注。
未捕获： GitHub构件路径（安装AEM代码同步，验证AEM设置）。 尚未
已在生产中验证。

排除帐户详细信息、组织ID、实际项目名称和存储库
标识符和应用程序ID。 使用空字段或中性夹具名称，其中
有可能。 存储库验证可以初始化代码，因此请先获得批准
捕获验证结果。

## 创建操作并审查生成的工作

文章： `/help/guides/creating-actions.md`

输出目录： `help/assets/guide-creating-actions/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `build-choice.png` | 自动选择生成操作，输入公共网站，并稳定启动控制（如果包含） | 操作 — 选择自动生成并输入公共网站 |
| `generating.png` | 正在运行生成、时间估计和转至操作 | 操作 — 生成正在运行 |
| `actions-ready-for-review.png` | 夹具操作名称、审核徽章和审核控件 | 操作 — 生成的操作可供审查，并且未部署 |
| `generated-action-review.png` | 操作详细信息、LLM Widget详细信息、Application Insights、ChatGPT扩展、**分支推送**&#x200B;通知（自己的存储库）和标记为已审核。 上次捕获：2026-11-13，Stage，GitLab应用程序；应用程序名称被掩盖 | 生成的操作审阅 — 推送分支并标记为已审阅 |

屏蔽私有存储库和拉取请求链接。 裁切生成的个人或
当文章仅需要审核状态时联系人详细信息。 不选择
**标记为已审核**，未经批准。

仅当批准在范围内并且
州确实存在。 不批准已生成的工作以满足屏幕快照要求
检查清单。

## 从头开始创建操作

文章： `/help/guides/create-action.md`

输出目录： `help/assets/guide-create-action/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `action-basic-info.png` | 操作详细信息：搜索产品、其代码标识符、描述以及`category`和`query`参数 | 创建新操作 — 包含操作信息和输入参数的操作详细信息 |
| `action-llm-settings.png` | 扩展的LLM设置：只读、幂等、开放世界注释、状态文本、可见性 | 创建新操作 — LLM设置 |
| `action-analytics-user-intent.png` | 应用程序分析：收集用户意图和默认说明 | 创建新操作 — Application Insights |
| `widget-metadata.png` | LLM构件详细信息：Edge Delivery Services块，示例构件域、构件描述和模板URL | 创建新操作 — LLM构件详细信息 |
| `widget-csp.png` | 模板URL和CSP配置域列表 | 创建新操作 — CSP配置 |

上次捕获：2026-11-13，暂存，对话框重构后(与操作编辑器相同的选项卡：
操作详细信息、LLM构件详细信息、应用程序分析、ChatGPT扩展；权限、
首选边框，并且删除了“文件参数”部分)。 仅示例值；对话框
取消而不保存。 红色轮廓是标注。

## 身份验证

文章： `/help/guides/authentication.md`

输出目录： `help/assets/guide-authentication/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `auth-core-settings.png` | 暂存、启用身份验证、`https://auth.example.com`、`catalog:read`、`profile:read`和高级设置 | 身份验证 — 启用身份验证并完成核心设置 |
| `auth-per-action.png` | 显示“无”、“必需”、“可选”和指定范围的夹具操作 | 身份验证 — 为每个操作选择身份验证模式和范围 |

使用未保存的设置并在以后将其丢弃。 验证保存的身份验证
保持不变。 resource-identifier步骤重用
`help/assets/guide-onboarding-agent/app-mcp-url.png`.

如果UI显示的警告与已部署的运行时或当前运行时冲突
平台行为，记录差异。 仅表格裁剪是合适的
在教学模式时，不要在未说明的情况下隐藏相关警告。

## 应用程序变量

文章： `/help/guides/app-variables.md`

输出目录： `help/assets/guide-app-variables/`

使用`GREETING_PREFIX`和`Good day`作为示例值，`Howdy`作为
替换值。 从不捕获实际配置值。

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `variables-empty.png` | 清空暂存工作区、Workspace选取器和添加 | 变量和密钥 — 空的阶段工作区 |
| `add-variable-dialog.png` | 未保存的GREETING_PREFIX变量和当前支持密码的通知 | 添加变量或密码 — 输入GREETING_PREFIX和“Good day” |
| `variable-added.png` | 具有名称、类型、值、时间戳和行控件的已批准夹具变量 | 变量和密码 — 舞台工作区中的GREETING_PREFIX |
| `update-variable-dialog.png` | 当前值好日子和未保存的新值好日子 | 更新GREETING_PREFIX — 将“Good day”（好日）更改为“Howdy”（好时） |
| `delete-variable-dialog.png` | 确认对话框但不确认删除 | 删除GREETING_PREFIX — 检查删除确认 |

打开对话框不会授权保存或删除。 重复使用安全的现有
夹具变量或创建夹具变量前询问。 仅保留较旧的映像之后
验证其字段和控件是否仍与当前UI匹配。

## ChatGPT扩展

文章： `/help/guides/chatgpt-extensions.md`

输出目录： `help/assets/guide-chatgpt-extensions/`

全局和线程入口点屏幕截图、显示设置以及作者提及
配置屏幕截图提供于2026-11-10，并发布为
记录如下。 其他检查点仍按计划执行，而不是按现有资产执行。 不要
添加文章图像链接，直到对真正的捕获进行清理并以可视方式查看为止
已审核。

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `extensions-tab.png` | 已保存的、由小组件支持的操作（已选择ChatGPT扩展） | ChatGPT扩展 — 入口点、显示模式和作者提及 |
| `global-thread-entrypoints.png` | 为“主页”小组件一起选择“全局”和“线程”，并取消选中“文件” | ChatGPT扩展 — 为Home操作选择的全局和线程 |
| `global-entrypoint-menu.png` | 客户端导航菜单中的Home入口点 | 显示Home全局入口点的ChatGPT导航菜单 |
| `global-entrypoint-open.png` | 完整客户端窗口，其中主页打开了全屏并且导航边栏可见 | 从全局入口点打开的主仪表板 |
| `thread-entrypoint-menu.png` | 扩展了插件的对话菜单 | 对话菜单 — 选择主页线程入口点 |
| `thread-entrypoint-open.png` | 对话旁边的主仪表板 | 在ChatGPT对话旁边打开主页仪表板 |
| `file-entrypoint.png` | 使用.csv的未保存文件入口点 | 文件入口点 — 为CSV文件提供自定义查看器 |
| `entrypoint-icon.png` | 未保存的可选图标由操作的选定入口点共享的URL | 入口点图标 — 设置可选共享操作图标 |
| `display-settings.png` | 支持的资源显示模式（内联、全屏）和&#x200B;**在主机默认显示处初始显示**；对这两种显示模式都进行了标注。 从未保存的&#x200B;**新建操作**&#x200B;对话框（位于9c1ccb1的本地UI `main`，Stage Unified Shell）中上次捕获的2026-12-18，随后已取消 | 显示模式 — 支持的模式和默认显示初始模式 |
| `composer-mentions.png` | 打开提及切换的搜索提及纯文本操作 | 搜索提及次数 — 启用作者提及次数 |
| `composer-mentions-query.png` | 带有可选字符串查询输入的搜索提及操作详细信息 | 搜索提及次数 — 可选字符串输入命名查询 |
| `composer-mentions-conflict.png` | 禁用提及切换和警告命名现有提供程序 | 编辑器提及不可用，因为搜索提及次数已是提供程序 |

使用已批准的非敏感目录夹具。 确认表单未自动保存
在输入示例值之前；随后放弃未保存的更改。 不要保存，
批准生成的操作，或仅部署以完成此核对清单。
第三方结果需要对兼容客户端进行身份验证访问。 文件
入口点需要桌面；工作浏览器不是经典ChatGPT。

### Entrypoint文档更新，2026-11-05

- Source：当前本地`llm-apps-ui`组件和输入验证，而不是
生产UI演练。
- 已删除快速操作控件。 全局、线程和文件使用
多个复选框，这些复选框支持为一个小组件进行多个选择。 图标URL是
由入口点共享的可选操作级别设置。
- 选择“文件”会在不存在时添加名为`file`的可选“对象”输入。
将File与Global或Thread结合使用要求输入保持可选状态。
- 已阻止浏览器检查，因为两个自动化浏览器配置文件均
已在使用中。 没有捕获到新的屏幕截图。

### 原始资料草稿，2026-11-03

- Source环境：本地UI/API/运行时/SDK实施，而不是已完成的实施
生产操作编辑器演练。
- 发布包验证确认了运行时1.3.0中的扩展API，并且
SDK 0.2.1。 这些是记录的基线版本，而不是声明每隔
这些确切的发行版本中引入了功能。
- 已检查OpenAI的公共扩展规范是否包含平台限制。
- 生产登录在单独的代理控制的浏览器中成功。 无应用程序
已保存设置，未选择夹具，并且未启动部署。
- 用户推迟了屏幕截图。 未捕获或替换新图像。
精确的生产控制标签和端到端主机行为仍需要
发布前的实时演练。

## 部署和测试

文章： `/help/guides/deploy-your-app.md`

| 输出目录 | 文件名 | 状态和有用上下文 |
|---|---|---|
| `help/assets/guide-onboarding-agent/` | `deploy-stage.png` | 目标环境暂存和部署控制，在开始之前 |
| `help/assets/guide-onboarding-agent/` | `app-mcp-url.png` | 当前测试应用程序信息卡、环境标签和复制URL；屏蔽每个运行时URL |
| `help/assets/guide-deploy/` | `deployment-history.png` | 不含应用程序标识符的环境、状态和部署日期列 |

在允许时，对测试卡和历史记录使用只读现有部署。
除非用户批准，否则不要启动部署以获取这些状态。
仅当状态同时为运行中或成功的部署对话框时才捕获
相关和授权。

对于`/help/guides/test-in-chatgpt.md`，保留的
`help/assets/guide-onboarding-agent/chatgpt-generated-app.png`演示了一个产品
响应。 它不会验证当前的设置UI。 新的ChatGPT或Claude设置
屏幕截图需要当前经过身份验证的访问；否则，请使用正式供应商
说明并忽略未验证的图像。

## Analytics设置

文章： `/help/guides/analytics-setup.md`

输出目录： `help/assets/guide-analytics/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `analytics-settings.png` | 应用程序设置， Analytics选项卡，启用分析，空数据流ID，扩展要求，禁用保存更改 | 应用程序设置，Analytics选项卡 — 启用Analytics已打开，一个空的数据流ID字段和展开的要求列表 |
| `datastream-analytics-service.png` | 使用虚拟报表包ID启用Data Collection、Add Service、Adobe Analytics | 添加服务 — 使用示例报表包ID启用Adobe Analytics |
| `datastream-platform-service.png` | 数据收集，仅选择事件数据集的Adobe Experience Platform服务 | Adobe Experience Platform服务 — 选定的事件数据集且已清除其他选项 |
| `datastream-services.png` | 已启用服务、虚拟数据流ID和映射架构的数据流详细信息 | 数据流详细信息 — 已启用两种服务，具有示例数据流ID和映射架构 |

永远不要捕获真正的数据流ID。 不要选择&#x200B;**保存更改**：保存后，
只有管理员才能更改数据流。 显示Experience Platform、Adobe Analytics、
和Customer Journey Analytics屏幕，仅显示特定于
LLM应用程序；链接到适用于其他所有内容的Experience League。 替换组织
名称、报表包ID、数据流ID、数据集ID、电子邮件和个人姓名
具有下列虚拟值： `example-org`、`demo.<suffix>`报表包、
`00000000-0000-0000-0000-000000000000`、`0000…0001`、`user@example.com`和
`Example User`.

## 准备提交

文章： `/help/guides/prepare-submission.md`

输出目录： `help/assets/guide-submission/`

| 文件名 | 状态和有用上下文 | 建议的替代文本 |
|---|---|---|
| `submission-card.png` | 生产部署后的应用程序页面，通过设置准备提交信息卡 | 准备提交 — 生产准备状态和设置 |
| `submission-setup.png` | 准备提交对话框、设置和准备、示例发布者详细信息以及两个图标均已保存 | 设置和准备 — 发布者和法律详细信息、批准的图标以及保存更改 |
| `submission-prepare.png` | 滚动到“准备包”的同一对话框，“准备就绪”显示“准备就绪”，复选框已清除 | 准备包 — 准备就绪、确认复选框和准备包 |
| `submission-progress.png` | 运行过程中显示相同的对话框 | 正在准备 — 进度条和开始时间 |
| `submission-results.png` | 使用占位符法律链接完成运行后的结果：准备工作需要引起注意，下载包被禁用 | 结果 — 准备摘要、下载报告、下载包和下载录制 |
| `submission-test-cases.png` | 结果，测试用例，第一例概述 | 测试案例 — 审查案例及其请求、预期行为和记录状态 |
| `submission-before-submit.png` | 结果，在提交列表和PASS/WARN/FAIL检查之前；在裁切下方运行ID | 提交之前 — 剩余详细信息、更新详细信息和包检查 |

在暂存环境中捕获，2026-11-13，从部署到生产环境的应用程序捕获。 仅使用
示例发布者值(`Frescopa Coffee (example)`， `https://www.example.com/...`)
和占位符图标。 每次准备运行都会调用已部署的应用程序，并执行
20分钟；仅在“结果”屏幕需要刷新时启动一次。 屏蔽MCP URL，
在结果捕获中运行ID和应用程序名称。

## 现有捕获来源

2026-10-19捕获运行使用了用户请求的本地UI，并具有匹配的UI/API
源检查。 它不建立生产奇偶校验。

- 原始捕获： `docs-captures/2026-10-19/`及其`full-review/`子目录。
- 较早的或替换的公共图像仍保留在本地`retired/`子目录中。
- 文档固定到达了生成的操作审阅阶段。 无操作
批准、拉取请求合并、部署或保存的身份验证/变量
更改是该捕获运行的一部分。
- 在以下时间之后，将保留以前运行中的变量行、更新和删除图像
根据当前实施检查其控件。
- 未重新捕获第三方设置屏幕。 过时的设置屏幕截图为
已删除，而不是显示为当前状态。

对于每次新刷新，请更新日期、源环境、验证状态，
和任何剩余的验证限制。 不要复制旧的来源
作为新抓获的证据。

### 操作编辑器开关移除，2026-10-19

已从运行中刷新`guide-creating-actions/generated-action-review.png`
删除编辑器的Enabled开关后的本地UI。 应用程序页面的可见性
开关保持操作开/关控制；型号和小组件曝光设置
保留在编辑器中。 存储库链接被屏蔽，帐户导航被屏蔽
已排除。 在此刷新期间未保存、批准、切换或部署任何操作。
原始捕获： `docs-captures/2026-10-19/remove-enabled/`。

### Analytics设置，2026-10-21

已从用户提供的`guide-analytics/analytics-settings.png`中刷新
`Screenshot 2026-10-21 at 11.48.36.png`，不是代理驱动的运行。 来源
环境：未记录且在映像上不可见；生产奇偶校验不是
已验证。 通过视觉审阅确认启用Analytics开启，数据流ID字段
为空，扩展了要求，并禁用了保存更改。 图像为
复制时未进行任何编辑；标识符或帐户详细信息不可见。

### 数据流屏幕截图，2026-10-19

已添加`guide-analytics/datastream-analytics-service.png`，
`datastream-platform-service.png`和现有`datastream-services.png`
内部数据收集捕获（2026-07-29和2026-10-19）。 报表包ID
和数据流ID已替换为虚拟文本叠加(`demo.aem.llm`和
`00000000-0000-0000-0000-000000000000`)；叠加字体为San Francisco，因此它
与产品字体略有不同。 无需平台服务映像
更改。 Analytics服务图像仍显示来自
原始捕获。 对最终图像执行OCR传递时，未找到原始标识符。
替换为新捕获，这些新的捕获使用在UI中键入的虚值，当
文章将下次更新。

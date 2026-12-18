---
title: 配置ChatGPT扩展
description: 配置ChatGPT扩展，包括Claude也支持的全局入口点，以及要求和疑难解答。
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1906'
ht-degree: 0%
---

# 配置ChatGPT扩展 {#chatgpt-extensions}

>[!IMPORTANT]
>
>所有AEM Sites Cloud Service客户都可以使用LLM应用程序来开发和管理自己的应用程序。 计数开始后，每个应用程序调用都将计入客户的AEM Sites内容请求。 Adobe将在计数生效之前公告计数率和开始日期。

这些设置使用OpenAI扩展元数据，并在&#x200B;**[!UICONTROL ChatGPT扩展]**&#x200B;中配置。 **全局入口点也在[!DNL Claude]**&#x200B;中使用相同的`openai/`元数据；不需要单独的配置。 **[!UICONTROL 初始显示]**&#x200B;首选项也适用于[!DNL Claude]。 本指南中的线程和文件入口点、支持的显示模式、作者提及和其他ChatGPT小部件功能仅适用于[!DNL ChatGPT]。

使用&#x200B;**[!UICONTROL ChatGPT扩展]**&#x200B;让用户直接打开您的应用程序，将其保留在对话旁边，查看支持的文件，或在撰写消息时查找项目。

**在本指南中：**&#x200B;了解如何配置这些可选功能，以及用户可以使用这些功能做什么。 例如，产品目录；请仅启用应用程序所需的功能。

屏幕截图中的红色轮廓突出显示步骤中使用的控件。 它们是文档注释，而不是UI错误指示器。

## 开始之前 {#before-you-begin}

您需要：

- 现有的LLM应用程序、更改它的权限以及任务的工作操作。 如果应用程序显示&#x200B;**[!UICONTROL 只读]**，请参阅[只读应用程序](/help/guides/permissions.md#read-only)。
- 已发布的用于直接打开或查看文件的构件。 纯文本操作可以提供提及搜索，但不能提供入口点。
- `@adobe/llm-apps-runtime` 1.3.0，对于小组件功能，`@adobe/llmapps-sdk` 0.2.1或更高版本支持。 需要时，请您的应用程序维护者确认这两个版本并更新提供的构件脚本。
- 连接的应用程序和兼容的客户端。 对于[!DNL ChatGPT]，请检查[平台支持](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#platform-support)。

>[!IMPORTANT]
>
>这些设置&#x200B;**不**&#x200B;构建文件查看器或实施搜索。 让您的维护者先准备所需的[操作](/help/guides/customize-handler.md)和[小组件](/help/guides/widgets.md)。

## 打开ChatGPT扩展 {#open-extensions}

1. 打开您的应用程序并选择&#x200B;**[!UICONTROL 操作]**。
1. 打开要配置的操作。
1. Select **[!UICONTROL ChatGPT扩展]**&#x200B;选项卡。

在创建操作期间也可以使用该选项卡。 本指南使用已审阅的现有操作。

Select **[!UICONTROL 编辑后保存更改]**。 要发布配置，请按照[部署您的应用程序](/help/guides/deploy-your-app.md)，然后[刷新ChatGPT连接](/help/guides/test-in-chatgpt.md#refresh-after-app-changes)或按照[Claude连接器测试说明](/help/guides/test-in-claude.md)操作。

## 选择用户打开您的应用程序的位置 {#configure-entrypoints}

**entrypoint**&#x200B;是一个用户无需请求模型调用应用程序即可打开应用程序的地方。

>[!NOTE]
>
>可以为同一构件选择多个入口点。 入口点提供了其他打开它的方法；它们不会取代正常的聊天调用。 当模型可以使用该操作时，用户仍然可以在聊天中询问它并接收其构件。

1. 在&#x200B;**[!UICONTROL 入口点]**&#x200B;下，可以选择在&#x200B;**[!UICONTROL 图标URL]**&#x200B;中输入公共HTTPS图像URL。 该图标由此操作的入口点共享；请使用允许您发布的图像。
1. 在&#x200B;**[!UICONTROL 用户可以打开此应用]**&#x200B;下，为同一构件选择以下复选框的任意组合。 如果操作不需要直接打开，则保留全部未选中。

   | 类型 | 结果 |
   |---|---|
   | **[!UICONTROL 全局]** | 直接从ChatGPT导航或克劳德工件中打开目录 |
   | **[!UICONTROL 线程]** | 将目录作为对话旁边的选项卡打开 |
   | **[!UICONTROL 文件]** | 在自定义查看器中打开匹配文件 |

1. 对于“全局”或“线程”，请确认操作无需输入即可工作。
1. 对于文件，请完成以下设置。

例如，选择“全局”和“线程”从导航或对话旁边打开相同的目录小组件。 如果小组件支持文件查看，您也可以选择“文件”。 当文件与全局或线程组合时，对于`file`输入，将&#x200B;**[!UICONTROL 必需]**&#x200B;保留为未选中状态：文件启动项仍提供文件对象，但全局和线程启动项没有输入。 处理程序和小组件必须支持这两种情况。 仅文件操作可能需要`file`。

![ChatGPT扩展 — 为Home操作选择了全局和线程，文件未选中，共享的可选图标URL](/help/assets/guide-chatgpt-extensions/global-thread-entrypoints.png)

**预期结果：**&#x200B;在[!DNL ChatGPT]或[!DNL Claude]中直接打开全局编录，或在[!DNL ChatGPT]中打开会话端选项卡。

### 从导航或对话中打开 {#test-global-thread}

以下用户提供的屏幕截图说明&#x200B;**Home**&#x200B;仪表板而不是目录示例。 导航和菜单的位置可能因客户端而异。

在&#x200B;**[!DNL ChatGPT]**&#x200B;中，对于&#x200B;**全局**，打开导航菜单，然后选择您应用程序的入口点。 在此示例中，入口点为&#x200B;**Home**。

![导航菜单打开且“主页”突出显示为全局入口点的Full ChatGPT窗口](/help/assets/guide-chatgpt-extensions/global-entrypoint-menu.png)

确认功能板打开了全屏，并且导航边栏仍然可用。

![显示从全局入口点打开的主仪表板的Full ChatGPT窗口](/help/assets/guide-chatgpt-extensions/global-entrypoint-open.png)

对于&#x200B;**线程**，打开对话菜单，选择&#x200B;**[!UICONTROL 插件]**，然后选择入口点。 确认小组件在对话旁边打开，而无需新的提示。

![侧栏已打开ChatGPT窗口，对话模糊，旁边打开了Home仪表板](/help/assets/guide-chatgpt-extensions/thread-entrypoint-open.png)

>[!IMPORTANT]
>
>[!DNL Claude]还支持使用相同`openai/`元数据的&#x200B;**全局入口点**。 无需单独的配置。

需要&#x200B;**具有[新Claude体验](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)的Claude Pro、Max、Ultra、Team或Enterprise**；不可免费。

要在&#x200B;**[!DNL Claude]**&#x200B;中打开全局入口点，请执行以下操作：

1. [将您的应用程序连接到Claude](/help/guides/test-in-claude.md#add-the-custom-connector)。
1. 侧栏中的Select **[!UICONTROL 项目]**。 在&#x200B;**[!UICONTROL 新建一些内容]**&#x200B;下，选择您应用程序的入口点。 根据需要滚动该行。
1. 或者，选择侧边栏中&#x200B;**[!UICONTROL 工件]**&#x200B;旁边的&#x200B;**+**，然后从菜单中选择入口点。 在此示例中，在连接的应用程序&#x200B;**测试llm应用程序**&#x200B;下选择&#x200B;**主页**。

![克劳德工件菜单显示连接的测试llm应用程序连接器的主全局入口点](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-menu.png)

**预期结果：**&#x200B;主页小部件直接在[!DNL Claude]中打开，没有提示或输入参数。

![Claude显示从全局入口点打开的Home仪表板，其中主机为Claude且处于全屏显示模式](/help/assets/guide-chatgpt-extensions/claude-global-entrypoint-open.png)

### 在应用程序中打开支持的文件 {#file-entrypoint}

文件入口点需要[!DNL ChatGPT]桌面。

对于已准备的CSV目录查看器：

1. Select **[!UICONTROL 文件]**&#x200B;复选框，选择&#x200B;**[!UICONTROL 添加扩展名]**，然后输入`.csv`。 将每个受支持的扩展添加到其自己的字段中。
1. 在&#x200B;**[!UICONTROL 操作详细信息]** > **[!UICONTROL 输入参数]**&#x200B;下，确认名为`file`且接受`name`和`resourceUri`的&#x200B;**对象**&#x200B;参数。 如果没有`file`参数，则选择“文件”将添加可选的对象输入；请检查任何现有的定义。 不需要其他输入。 如果还选择了“全局”或“线程”，则保留`file`为可选选项。
1. 在支持的桌面客户端中，使用您的应用程序打开一个非敏感的`.csv`文件。

**预期结果：**&#x200B;您的小组件显示文件。 此外，保存编辑内容需要实施编辑支持和可写文件。

>[!IMPORTANT]
>
>文件入口点与上载的文件参数不同。 它们会收到打开的文件资源引用，而不是上传下载URL或文件ID。

## 选择应用程序的显示方式 {#display-settings}

在&#x200B;**[!UICONTROL 显示模式]**&#x200B;下：

1. Select构件的&#x200B;**[!UICONTROL 支持的资源显示模式]**： **[!UICONTROL 内联]**、**[!UICONTROL 全屏]**，或同时使用两者。 将这两个选项都保留为未选中状态以使用主机默认值。
1. 将&#x200B;**[!UICONTROL 初始显示]**&#x200B;设置为&#x200B;**[!UICONTROL 主机默认值]**、**[!UICONTROL 内联]**&#x200B;或&#x200B;**[!UICONTROL 全屏]**。 如果选择支持的模式，则必须包括初始模式。 当模型在[!DNL Claude]中启动小组件时适用相同的首选项。

这些是首选项；主机选择最终演示文稿。 全屏不创建侧面板选项卡：请为此使用线程入口点。

![显示模式 — 取消选中内联和全屏，初始显示设置为主机默认值；红色轮廓标记两个设置](/help/assets/guide-chatgpt-extensions/display-settings.png)

检查构件在广告的每个模式中是否保持可用。

## 让人们在编辑器中查找资源 {#composer-mentions}

通过作者提及，用户可在编写消息时搜索和选择目录项。 使用已返回可选搜索结果的操作。

使用[!DNL ChatGPT]桌面或工作浏览器，而不是经典[!DNL ChatGPT] Web。

1. 打开搜索操作并选择&#x200B;**[!UICONTROL 操作详细信息]**。
1. 确认名为`query`的&#x200B;**String**&#x200B;输入接受空文本，不含其他必需输入。
1. 在&#x200B;**[!UICONTROL LLM设置]**&#x200B;下，启用&#x200B;**[!UICONTROL 只读提示]**&#x200B;和&#x200B;**[!UICONTROL 在应用程序表面]**&#x200B;中显示为Widget。 搜索操作必须为只读。
1. 在&#x200B;**[!UICONTROL ChatGPT扩展]**&#x200B;中，打开&#x200B;**[!UICONTROL 启用作者提及]**。
1. 每个应用程序只允许一个提供程序。 如果替换旧提供程序，请在启用新提供程序之前禁用并保存旧提供程序上的提及内容。

**预期结果：**&#x200B;在应用程序的编辑器提及搜索中搜索已知产品，选择它，并确认消息中引用了预期的资源。

可见性设置使搜索操作对应用程序可用。 该提供商不需要自己的可视化构件。

以下示例使用&#x200B;**搜索提及次数**，该纯文本操作用于搜索合成文档而不是目录。 其`query`输入是&#x200B;**字符串**，未选中&#x200B;**必需**。

![搜索提及操作详细信息 — 名为query](/help/assets/guide-chatgpt-extensions/composer-mentions-query.png)的可选字符串输入

在同一操作的&#x200B;**[!UICONTROL ChatGPT扩展]**&#x200B;选项卡中，**[!UICONTROL 启用作者提及]**&#x200B;已打开。

![搜索提及 — 为纯文本操作启用了作者提及](/help/assets/guide-chatgpt-extensions/composer-mentions.png)

如果另一个操作已提供提及搜索，则切换将不可用，并且会出现一条警告来标识该操作。 在启用替换之前，禁用现有提供程序上的提及并保存。

![编辑器提及不可用，因为搜索提及已提供对应用程序的提及搜索](/help/assets/guide-chatgpt-extensions/composer-mentions-conflict.png)

## 其他ChatGPT小组件功能 {#additional-widget-features}

SDK还支持特定于ChatGPT的深层链接、扩展选择上下文、可编辑的草稿和对话定位。 这些需要构件实施，而不是此选项卡中的另一个开关。

| 如果您的小组件提供 | 尝试 |
|---|---|
| 指向项目的链接 | 打开链接，并确认显示目标产品 |
| 选择上下文 | Select是一款不敏感的产品，您可以询问相关问题 |
| 草稿或新对话控件 | 确认消息在预期位置打开，且草稿未自动提交 |

基本构件消息传送和其他标准SDK API并非仅限ChatGPT。 询问您的维护者您的小组件实施了哪些扩展；请参阅[SDK文档](https://www.npmjs.com/package/@adobe/llmapps-sdk)。

## 更改或删除扩展 {#change-or-remove}

在同一选项卡中，清除入口点的复选框或关闭&#x200B;**[!UICONTROL 启用作者提及]**。 如果没有剩余扩展名，则清除文件。 要删除共享图标，请选择&#x200B;**[!UICONTROL 清除图标]**。 若要恢复显示默认值，请清除支持的模式并将&#x200B;**[!UICONTROL 初始显示]**&#x200B;设置为&#x200B;**[!UICONTROL 主机默认值]**。

删除入口点不会删除操作或用户文件。 请参阅[字段定义和规则](/help/reference/reference-docs.md#chatgpt-extension-fields)。

## 疑难解答 {#troubleshooting}

| 您所看到的内容 | 要做什么 |
|---|---|
| 缺少一个或多个控件 | 检查[客户端支持](#before-you-begin)。 对于入口点，确认配置了构件。 克劳德兼容性仅适用于全局入口点；请连接应用程序并查看工件 |
| 将报表保存为不兼容的必需输入 | 全局/线程供应没有输入，文件供应`file`和提及供应`query`。 要求维护人员解决不匹配问题；请勿删除操作所需的输入 |
| 文件设置或查看失败 | 添加支持的扩展，确认对象`file`输入，并使用兼容的桌面客户端。 构件必须实施该文件格式 |
| 文件保存失败 | 确认编辑支持和写入权限。 协调冲突而不是覆盖较新的内容；减少超大内容 |
| 图标URL无法保存 | 输入有效的图像URL或数据URI，或清除可选图标。 首选公共HTTPS图像URL |
| 显示设置被拒绝或忽略 | 在支持的模式中包含初始模式。 主机控制最终演示 |
| 无法启用提及 | 检查只读行为、应用程序可见性和`query`输入。 在启用旧提供程序之前，保存旧提供程序的删除操作 |
| 搜索未返回任何项目或出错 | 尝试已知项目。 空结果可能有效；向搜索维护者报告缺少已知项目或错误 |
| 无法加载操作 | 在提供时使用&#x200B;**[!UICONTROL 重试加载应用程序操作]** |
| 草稿创建失败 | 检查客户端支持。 不自动发送预期为草稿的消息 |
| 缺少保存的更改 | 部署到已测试的环境，刷新连接，并确认发布构件更改 |
| 保存不支持的设置入口点块 | Select支持的“全局”、“线程”或“文件”复选框，或保留所有未选中复选框 |

如需支持，请记录应用程序、环境、客户端、失败步骤和可见错误。 不包括令牌、私有URL或敏感数据。

## 后续内容 {#whats-next}

- [部署您的应用程序](/help/guides/deploy-your-app.md)
- [将LLM应用程序作为ChatGPT插件进行测试](/help/guides/test-in-chatgpt.md)
- [自定义生成的构件](/help/guides/widgets.md)

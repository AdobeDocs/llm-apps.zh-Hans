---
title: 创建您的应用程序
description: 从您的网站在游乐场中创建一个Adobe LLM应用程序，或将您自己的存储库添加到Cloud Manager中。
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# 创建您的应用程序 {#create-first-app}

>[!IMPORTANT]
>
>所有AEM Sites Cloud Service客户都可以使用LLM应用程序来开发和管理自己的应用程序。 计数开始后，每个应用程序调用都将计入客户的AEM Sites内容请求。 Adobe将在计数生效之前公告计数率和开始日期。

LLM应用程序需要两个存储库（一个用于其操作处理程序，一个用于其小组件），以及运行它们的服务。 如[概述](/help/overview/overview.md#key-concepts)中所述，**操作处理程序**&#x200B;执行一项任务，如查找产品，而&#x200B;**小组件**&#x200B;在对话中将结果显示为交互式体验。 [!DNL Adobe I/O Runtime]运行已部署的处理程序，[!DNL Edge Delivery Services]提供小组件。

**在本指南中：**&#x200B;了解如何在游乐场和您自己的存储库之间进行选择，以及如何使用每个选项创建应用程序。 然后，测试Playground应用程序，或继续[为具有您自己的存储库的应用程序创建操作](/help/guides/creating-actions.md)。

## 选择创建应用程序的方式 {#choose-option}

打开[Adobe LLM应用程序](https://experience.adobe.com/llm-apps)。 欢迎页面提供了两种创建应用程序的方法：

![欢迎页面 — 创建LLM应用程序并在游乐场中尝试；红色轮廓标记两个选项](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL 在游乐场尝试]** | **[!UICONTROL 创建LLM应用程序]** |
|---|---|---|
| 使用它可以 | 使用从您的网站构建的可立即测试的应用程序，在几分钟内探索体验。 | 在您拥有的存储库中构建应用程序。 |
| 您提供 | 应用程序名称、您的网站URL、AEM项目和环境以及数据区域。 | 向[!DNL Cloud Manager]添加了两个存储库：应用程序名称、AEM环境和数据区域。 您还需要该环境中的[权限](/help/guides/permissions.md#own-repositories)。 |
| 存储库 | Adobe在[!DNL GitHub]上创建并托管这些服务器。 您可以邀请协作者加入这些团队。 | 您的存储库，位于[!DNL GitHub]、[!DNL GitHub Enterprise]、[!DNL GitLab]、[!DNL Bitbucket]或[!DNL Azure DevOps]。 |
| 操作 | Adobe会分析您的网站、生成操作并审查这些操作，然后将应用程序自动部署到暂存环境（通常在30-40分钟内）。 | 您可以从应用程序页面开始生成操作，或自行创建操作，然后查看并部署它们。 |

UI将游乐场描述为沙盒环境：您的生产网站、应用程序和现有配置不会发生更改。 将Playground应用程序移动到您自己的存储库中尚不可用。 请参阅[移至您自己的存储库](#move-to-your-own-repositories)。

## 创建工作区应用程序 {#playground}

1. 在欢迎页面上，选择&#x200B;**[!UICONTROL 在游乐场中尝试]**。 您也可以在具有您自己的存储库的应用程序页面上，从&#x200B;**您的应用程序**&#x200B;旁边的菜单中选择&#x200B;**[!UICONTROL 创建游乐场应用程序]**。
1. 输入&#x200B;**[!UICONTROL LLM应用名称]**。 使用标识品牌或体验的名称，如&#x200B;*Frescopa Coffee*。
1. 输入代表您品牌的产品、服务或客户任务的公共网站的&#x200B;**[!UICONTROL 网站URL]**，例如`https://frescopa.coffee/`。 平台会分析此网站以生成应用程序的操作。 使用您有权分析的网站。
1. 在&#x200B;**[!UICONTROL 谁可以管理此应用程序？]**&#x200B;下，选择应用程序所属的&#x200B;**[!UICONTROL AEM程序]**&#x200B;和&#x200B;**[!UICONTROL AEM环境]**。 您的AEM项目和环境未发生更改。
1. 在&#x200B;**[!UICONTROL 应用程序分析数据区域]**&#x200B;下，选择&#x200B;**[!UICONTROL 美国(US)]**&#x200B;或&#x200B;**[!UICONTROL 欧洲(EU)]**。
1. Select **[!UICONTROL 创建应用程序]**。

![创建您的LLM应用程序 — 使用应用程序名称、网站URL、选定的AEM程序和AEM环境（名称被掩盖）以及数据区域的“游乐场”应用程序详细信息；红色的大纲标记谁可以管理此应用程序？](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>创建应用程序后，无法更改AEM程序、AEM环境和Application Insights数据区域。 区域可确定应用程序Application Insights数据存储的位置。

要离开而不创建应用程序，请选择&#x200B;**[!UICONTROL 取消]**，然后选择&#x200B;**[!UICONTROL 放弃]**。

### 等待游乐场准备就绪 {#playground-setup}

应用程序页面显示&#x200B;**[!UICONTROL 我们正在使用当前阶段设置您的游乐场]**，从设置工作区并生成操作到生成测试环境。 设置通常需要30-40分钟。 您可以离开页面；后台将继续进行设置。

在安装过程中，平台：

1. 创建应用程序的存储库并连接构件站点。
1. 分析网站并确定应用程序的客户任务。
1. 生成操作：元数据、带测试的处理程序和小部件。
1. 审查生成的操作并将应用程序部署到暂存环境。

如果安装程序失败，请阅读&#x200B;**[!UICONTROL 安装程序未完成]**&#x200B;下的消息，然后选择&#x200B;**[!UICONTROL 重试]**。 如果页面无法检查进度，安装程序将在后台继续；请选择&#x200B;**[!UICONTROL 再次检查]**。 如果页面显示&#x200B;**[!UICONTROL 您的应用程序未部署到暂存环境]**，请[自行查看操作](/help/guides/creating-actions.md#review-generated-actions)和[部署应用程序](/help/guides/deploy-your-app.md)。

>[!IMPORTANT]
>
>生成的处理程序使用您网站中的代表性示例数据。 游乐场不会将您的应用程序连接到生产API、实时库存、付款服务或预订系统。

### 使用游乐场 {#use-the-playground}

安装完成后，应用程序页面显示&#x200B;**您的启动项路径**&#x200B;和&#x200B;**如何使用游乐场**：

![游乐场应用程序页面 — 您的启动路径、测试环境链接、生成的带有构件预览的操作和部署；红色轮廓标记复制URL、管理操作和部署](/help/assets/guide-infrastructure/playground-home.png)

1. **测试您的应用程序并与队友共享链接。** Select **[!UICONTROL 复制URL]**&#x200B;以复制&#x200B;**[!UICONTROL 测试环境]**&#x200B;链接，即应用程序的暂存MCP服务器URL。 使用该插件在[ChatGPT](/help/guides/test-in-chatgpt.md)或[Claude](/help/guides/test-in-claude.md)中测试应用程序，并与您的团队共享。 Select **[!UICONTROL 请参阅准则]**&#x200B;以了解测试指南。
1. **检查我们为您创建的操作和小组件。** 每个信息卡都会显示一个操作及其小组件的预览。 Select **[!UICONTROL 管理操作]**&#x200B;以打开操作、编辑操作或添加新操作。 请参阅[查看生成的操作](/help/guides/creating-actions.md#review-generated-actions)。
1. **自定义应用并部署更改。** 更改处理程序存储库中的业务逻辑或构件存储库中的UI，然后选择&#x200B;**[!UICONTROL 部署]**。 Select **[!UICONTROL 自定义指南]**&#x200B;以获取帮助。 请参阅[自定义生成的处理程序](/help/guides/customize-handler.md)和[自定义生成的构件](/help/guides/widgets.md)。

### 在游乐场存储库中工作 {#playground-repository-access}

Adobe在[!DNL GitHub]上托管游乐场应用程序的存储库。 若要使用它们，请打开应用程序的&#x200B;**[!UICONTROL 设置]**，然后打开&#x200B;**[!UICONTROL 常规]**。 在&#x200B;**[!UICONTROL 存储库访问]**&#x200B;下：

1. 输入&#x200B;**[!UICONTROL GitHub用户名]**。 协作者不需要属于您的组织。
1. 在&#x200B;**[!UICONTROL 访问]**&#x200B;下，选择&#x200B;**[!UICONTROL 可以编辑]**&#x200B;或&#x200B;**[!UICONTROL 可以查看]**。
1. Select **[!UICONTROL 邀请]**。

![应用程序设置 — 存储库部分包含屏蔽的存储库名称，存储库访问包含概述的GitHub用户名、访问和邀请控件](/help/assets/guide-infrastructure/playground-repository-access.png)

每个邀请都会提供对两个存储库的访问权限。 一个应用程序最多可以有10个协作者。 上面的&#x200B;**[!UICONTROL 存储库]**&#x200B;部分列出了存储库；在创建应用程序后无法更改这些存储库。

### 移至您自己的存储库 {#move-to-your-own-repositories}

**您的启动项路径**&#x200B;通过&#x200B;**迁移**、**提交到平台**&#x200B;和&#x200B;**上线**&#x200B;继续。 将Playground应用程序迁移到您自己的存储库尚不可用。 若要移动到您现在拥有的存储库，请[创建具有您自己的存储库的应用程序](#your-own-repositories)；该平台仍会从您的网站生成其操作。 您还可以联系AEM支持部门以获取有关移动应用程序的帮助。

## 创建具有您自己的存储库的应用程序 {#your-own-repositories}

在欢迎页面上，选择&#x200B;**[!UICONTROL 创建LLM应用程序]**。 您也可以在具有您自己的存储库的应用程序页面上，从&#x200B;**您的应用程序**&#x200B;旁的菜单中选择&#x200B;**[!UICONTROL 创建新应用程序]**。 **[!UICONTROL 创建LLM应用程序]**&#x200B;向导包含三个步骤：

**操作基础结构设置→Widget基础结构设置→应用程序详细信息。**

[!DNL LLM Apps]使用您的Adobe帐户通过[!DNL Cloud Manager]访问您的存储库。 您未安装[!DNL GitHub]应用。

### 开始之前 {#own-repositories-prerequisites}

- 在AEM环境中管理应用程序将属于该应用程序的权限：访问其[!DNL Cloud Manager]程序、**开发人员**&#x200B;角色、[!DNL App Builder]权利以及环境中的&#x200B;**AEM管理员**&#x200B;成员资格。 查看[创建和管理应用的权限](/help/guides/permissions.md)。
- 同一[!DNL Cloud Manager]项目中的两个存储库，一个用于操作处理程序，另一个用于小组件。 空存储库没有问题，包括仅包含自述文件的Git主机的存储库。
- 两个存储库[都作为专用存储库添加到Cloud Manager](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-manager/content/managing-code/external-repositories)，所有权已验证，状态为&#x200B;**就绪**。 [!DNL Cloud Manager]必须能够向其写入；只读访问令牌不够。

仅列出您自己托管的存储库。 不支持[!DNL Cloud Manager]中由Adobe托管的存储库。

#### 您的Widget存储库是一个Edge Delivery Services站点 {#widget-repository-is-an-eds-site}

小组件从[!DNL Edge Delivery Services] (EDS)网站提供，您的小组件存储库保存该网站的代码。 确保Widget存储库属于EDS站点，或将要属于EDS站点。 有两种方法可以设置一个：

- **任何Git提供商，带您自己的Git。** 在[!DNL Cloud Manager]中创建EDS站点，并使用&#x200B;**自带Git**&#x200B;将其链接到您的存储库。 [!DNL Cloud Manager]然后将存储库的代码同步到站点。 请在启动向导之前执行此操作。 查看[自带Git](https://www.aem.live/developer/byo-git)。
- **具有AEM代码同步的[!DNL GitHub]存储库。** 自行设置EDS站点，如[Edge Delivery Services教程](https://www.aem.live/developer/tutorial)中所述。 该向导将指导您完成安装AEM代码同步并在验证存储库后检查访问权限。

构件步骤将检测适用的情况。 请参阅[设置构件基础结构](#set-up-the-widget-infrastructure)。

>[!TIP]
>
>即使贵公司已拥有EDS站点，请为您的[!DNL LLM Apps]小组件创建一个单独的EDS站点。

>[!NOTE]
>
>对于空存储库，验证会写入初始项目文件。 在选择&#x200B;**[!UICONTROL 验证存储库]**&#x200B;之前，请选择用于此应用的存储库。

### 设置操作基础结构

操作存储库包含在LLM平台调用操作时运行的服务器端处理程序和测试。

1. 在&#x200B;**[!UICONTROL Cloud Manager项目]**&#x200B;下，选择包含操作存储库的项目。
2. 在&#x200B;**[!UICONTROL Cloud Manager存储库]**&#x200B;下，选择操作存储库。 如果缺少该列表，请在[!DNL Cloud Manager]中添加它并&#x200B;**[!UICONTROL 转到Cloud Manager]**，然后刷新该列表。
3. Select **[!UICONTROL 验证存储库]**。 验证使用Adobe LLM应用程序样板初始化空存储库。 现有存储库必须包含兼容的操作项目。
4. 显示&#x200B;**[!UICONTROL 存储库已验证]**&#x200B;时，选择&#x200B;**[!UICONTROL 下一步]**。

![操作基础结构设置 — 已选择Cloud Manager项目和存储库，已验证存储库](/help/assets/guide-infrastructure/action-repository.png)

平台将生成的操作代码推送到该存储库的分支。 选择&#x200B;**[!UICONTROL 标记为已审阅]**&#x200B;将合并分支。 请参阅[创建操作](/help/guides/creating-actions.md)。

### 设置构件基础设施 {#set-up-the-widget-infrastructure}

小组件是附加到操作的可选可视化响应，例如产品卡或预订表单。 Edge Delivery Services (EDS)从使用您的小组件存储库的站点为它们提供服务。

1. 在&#x200B;**[!UICONTROL 构件源]**&#x200B;下，手动选择&#x200B;**[!UICONTROL Select构件存储库]**。

   ![构件基础设施设置 — 手动使用Select构件存储库的构件源](/help/assets/guide-infrastructure/widget-source.png)

2. **[!UICONTROL Cloud Manager项目]**&#x200B;是操作存储库的项目，无法更改。
3. 在&#x200B;**[!UICONTROL Edge Delivery Services存储库]**&#x200B;下，选择小组件存储库。 请勿选择操作存储库。
4. Select **[!UICONTROL 验证存储库]**。 验证使用AEM样板初始化空存储库。 现有存储库必须是兼容的EDS项目。

后续操作取决于构件存储库的托管位置。

#### 其他提供商上的Widget存储库（自带Git） {#widget-repository-byog}

对于[!DNL GitLab]、[!DNL Bitbucket]、[!DNL Azure DevOps]或[!DNL GitHub Enterprise]上的存储库，验证会找到[!DNL Cloud Manager]链接到存储库的EDS站点。 向导显示&#x200B;**[!UICONTROL Edge Delivery Services站点]**&#x200B;下的站点。

![构件基础架构设置 — Cloud Manager已验证构件存储库并将其同步到Edge Delivery Services站点](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager]将存储库的代码同步到该站点，因此您不需要AEM代码同步。 Select **[!UICONTROL 下一步]**。

如果验证报告未链接任何站点，请使用&#x200B;**自带Git**&#x200B;将存储库链接到[!DNL Cloud Manager]中的EDS站点，然后再次验证。 查看[自带Git](https://www.aem.live/developer/byo-git)。

#### GitHub上的构件存储库 {#widget-repository-github}

[!DNL GitHub]存储库使用AEM代码同步来发布其代码。 验证后，该向导显示&#x200B;**[!UICONTROL 安装AEM代码同步]**。 使用相同的Adobe帐户来访问[!DNL LLM Apps]、AEM站点访问权限和DA写入权限。

##### 设置AEM站点访问 {#aem-site-access}

**新安装：** Select **[!UICONTROL 安装AEM代码同步]**，并授予它访问构件存储库的权限。 完成安装确认页面上的安装向导，将自己添加为站点管理员。

**现有EDS站点：**&#x200B;保留AEM Code Sync安装，并确认它涵盖所选的Widget存储库。 要求现有站点管理员在`https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>`打开AEM用户管理员，并添加具有`admin`角色的Adobe帐户。 您无需重新安装“代码同步”。

将`<org>`和`<site>`替换为您的AEM组织和网站名称。 站点管理员可以确认这些值。

##### 授予DA写入权限 {#da-write-access}

对于新站点和现有站点，请要求DA组织管理员：

1. 在`https://da.live/config#/<org>/`处打开DA配置，将`<org>`替换为存储网站内容的DA组织。
2. 打开&#x200B;**权限**&#x200B;表。 如果表不存在，请选择&#x200B;**[!UICONTROL 添加表]**，将其命名为`permissions`，并添加列标题&#x200B;**路径**、**组**&#x200B;和&#x200B;**操作**。 您还可以添加一个&#x200B;**注释**&#x200B;列来说明每个规则。
3. 添加一行以授予您的Adobe帐户对网站中所有内容的写入访问权限：在&#x200B;**路径**&#x200B;中使用网站的内容路径，在&#x200B;**组**&#x200B;中使用您的Adobe帐户电子邮件，在&#x200B;**操作**&#x200B;中使用您的`write`帐户。 保存配置。

   ![DA权限表，其中显示了“组”列中的示例帐户和“操作”列中的写入权限](/help/assets/guide-infrastructure/da-write-permissions.png)

   屏幕截图使用虚构的帐户。 将`widget-author@example.com`替换为您的Adobe帐户电子邮件，并使用您网站的内容路径而不是组织范围的`/ + **`示例。 `CONFIG`行适用于配置管理员；您无需更改它即可授予内容访问权限。

AEM站点角色不授予DA写入权限。 您不需要组织范围的写入权限。

有关配置DA权限的详细信息，请参阅[权限和安全性](https://www.aem.live/docs/ew/administering/permissions)。

##### 验证AEM设置 {#validate-aem-setup}

1. 返回到[!DNL LLM Apps]并选择&#x200B;**[!UICONTROL 验证AEM设置]**。
2. 显示&#x200B;**[!UICONTROL AEM安装验证]**&#x200B;时，选择&#x200B;**[!UICONTROL 下一步]**。

如果验证失败，请按照消息检查[AEM站点访问](#aem-site-access)或[DA写入访问](#da-write-access)，然后再次验证。

>[!NOTE]
>
>此向导将&#x200B;**[!UICONTROL 使用Cloud Manager Edge Delivery Services]**&#x200B;标记为&#x200B;**[!UICONTROL 即将推出]**，不允许进行选择。 使用手动构件存储库选项。

## 输入应用程序详细信息 {#app-details}

最后一个向导步骤是&#x200B;**[!UICONTROL 应用详细信息]**。

1. 输入&#x200B;**[!UICONTROL LLM应用名称]**。 使用标识品牌或体验的名称，如&#x200B;*Frescopa Coffee*。
2. 在&#x200B;**[!UICONTROL 谁可以管理此应用程序？]**&#x200B;下，**[!UICONTROL AEM程序]**&#x200B;是操作存储库的程序。 此处不能更改。
3. 在&#x200B;**[!UICONTROL AEM环境]**&#x200B;下，选择应用程序所属的环境。 该应用程序从该环境继承其权限：如果在此环境的“创作”或“发布”的&#x200B;**AEM管理员**&#x200B;配置文件中，将用户列在&#x200B;**[!UICONTROL 用户]**&#x200B;下，则用户可管理该应用程序，并且还在您的组织中拥有&#x200B;**开发人员**&#x200B;角色和[!DNL App Builder]访问权限。 仅列出您满足这些要求的环境。 查看[创建和管理应用的权限](/help/guides/permissions.md)。
4. 在&#x200B;**[!UICONTROL 应用程序分析数据区域]**&#x200B;下，选择&#x200B;**[!UICONTROL 美国(US)]**&#x200B;或&#x200B;**[!UICONTROL 欧洲(EU)]**。
5. Select **[!UICONTROL 创建应用程序]**。

>[!IMPORTANT]
>
>创建应用程序后，无法更改AEM程序、AEM环境和Application Insights数据区域。 区域可确定应用程序Application Insights数据存储的位置。

关联应用程序不会更改AEM项目或环境中的任何内容。

如果没有可用的AEM程序，请咨询您的管理员以获取访问权限。 如果加载程序失败，请选择&#x200B;**[!UICONTROL 重试加载程序]**。 如果没有符合条件的环境，请向您的管理员请求在[创建和管理应用的权限](/help/guides/permissions.md#own-repositories)中所述的缺失访问权限。

向导会在创建后打开应用程序页面。 创建应用程序&#x200B;**不会**&#x200B;生成启动操作；请从应用程序页面启动它。

要稍后检查存储库，请打开应用程序的&#x200B;**[!UICONTROL 设置]**。 **[!UICONTROL 存储库]**&#x200B;部分显示每个存储库的程序和名称，对于使用自带Git的小组件存储库，显示其EDS网站和来源。 创建应用程序后，无法更改存储库。

![应用程序设置 — 包含样板和Edge Delivery Services存储库的存储库部分，包括链接的网站和来源](/help/assets/guide-infrastructure/settings-repositories.png)

之前使用Adobe LLM应用程序[!DNL GitHub]应用程序创建的应用程序将继续使用其现有存储库。

## 后续步骤

- **游乐场应用：**&#x200B;[使用测试链接测试它](#use-the-playground)，然后[自定义处理程序](/help/guides/customize-handler.md)和[小组件](/help/guides/widgets.md)。
- **使用您自己的存储库**&#x200B;继续执行[创建操作](/help/guides/creating-actions.md)以分析网站或自行创建操作。

有关操作元数据、处理程序、小部件和已部署的MCP服务器之间的关系，请参阅[如何将应用程序连接在一起](/help/guides/app-architecture.md)。

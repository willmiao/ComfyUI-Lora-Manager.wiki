# LM Civitai 浏览器扩展

**LM Civitai Extension** 可将受支持的 Civitai、CivArchive 和 Genur.art 页面连接到你的 LoRA Manager 后端。它提供库内状态、下载控制、Recipe 导入和 ComfyUI 集成，同时不替代核心 LoRA Manager 应用。

LoRA Manager 及其自定义节点不依赖该扩展。

![Civitai 模型卡片显示下载操作和库内状态](./wiki-images/civitai-extension-cards.jpg)

**跳转：** [快速开始](#快速开始) · [日常使用](#日常使用) · [高级与参考](#高级与参考) · [故障排查](#故障排查) · [隐私与安全](#隐私与安全)

## 快速开始

### 1. 安装

| 浏览器 | 安装方式 |
| --- | --- |
| Google Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm) |
| Microsoft Edge、Brave、Opera | 通过浏览器对 Chrome 扩展的支持安装 Chrome Web Store 版本 |
| Firefox 142 或更高版本 | [经 Mozilla 审核的 XPI](https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi) |

**许可证。** 符合条件的新用户可获得 **7 天全功能试用**。试用期结束后如需继续使用，需要有效的 Supporter 许可证。月度支持者和符合条件的一次性捐赠者可按支持计划获得许可证。打开 **Pro** 标签页查看 **License Status** 并激活密钥。

**Help** 标签页包含设置指南、更新日志、支持链接，以及扩展和后端版本信息。弹窗包含 **Downloads**、**Settings**、**Pro** 和 **Help** 四个标签页；使用弹窗顶部按钮切换浅色和深色主题。Firefox 还提供侧边栏，可常驻显示下载视图。

### 2. 连接

1. 启动 LoRA Manager，并确保浏览器所在设备可以访问其页面。
2. 点击 LM Civitai Extension 的工具栏图标，打开 **Settings**。
3. 在 **Backend Configuration** 下填写 **LoRA Manager Address**，然后点击 **Apply**。
4. 确认扩展名称旁的状态点为绿色。将鼠标悬停在状态点上可查看连接详情。

![扩展 Settings 标签页中的 Backend Configuration 区域](./wiki-images/lm-extension-backend-settings.png)

可接受的地址格式：

- `8188` 连接到 `127.0.0.1:8188`。
- `host:port` 连接到另一台机器，例如 `192.168.1.10:8188` 或 `comfy.lan:8188`。
- `https://host[:port]` 连接到 HTTPS 反向代理，例如 `https://<pod-id>-8188.proxy.runpod.net`。

只填写协议、主机和可选端口，不要填写 URL 路径。仅填写主机名时，使用 HTTP 的 `8188` 端口；`https://` 地址未指定端口时使用 `443`。

对于非本机地址，点击 **Apply** 并批准浏览器的主机权限请求。如果拒绝或之后撤销该权限，请返回 **Settings** 并再次点击 **Apply**。HTTP 和 HTTPS 来源需要分别授权。

如需配置 TLS 反向代理、mTLS、SSH 端口转发或 `socat`，请参阅[高级与参考](#高级与参考)中的 **远程访问、反向代理与 SSH**。

### 3. 开始使用

打开受支持的 Civitai 模型页，点击 **Download via LM**。可在 **Downloads** 标签页查看下载队列。如需将图片的资源、提示词和参数保存为 Recipe，请打开 Civitai 图片页并点击 **Import as Recipe**。

如需获得最完整的支持，请使用当前版本的 LoRA Manager 后端。**Help → Version Information** 会显示扩展和后端版本，并在后端过旧时发出警告。见[高级与参考](#高级与参考)中的 **后端版本兼容性**。

## 日常使用

### 模型卡片与版本

在受支持的 Civitai 页面上，模型卡片和模型页可显示：

- **Available**：蓝色下载操作会将所选模型或版本发送到 LoRA Manager。
- **In library**：绿色对勾表示模型或版本已在你的库中；数字表示本地存在多个版本。
- **Downloaded before**：单独的下载图标表示该版本此前已下载，但当前未在库中检测到。
- **待处理、排队、暂停或下载中**：在 Civitai 支持的情况下，该操作会反映由 LoRA Manager 管理的队列状态和进度。

#### Model Versions 对话框

可通过以下任一入口打开 **Model Versions**：

- **模型卡片：** 将鼠标悬停在扩展显示的库内状态/下载指示器上，然后点击 **View all versions**。
- **模型页：** 点击紧邻版本按钮之前的 **View all versions** 图标。

该对话框汇总模型可用版本及其库内状态。根据后端支持情况，你可以：

- 选择多个版本并点击 **Download Selected**。
- 使用 **Mark downloaded** 或 **Unmark downloaded**，保持“此前已下载”记录准确。
- 对库内版本使用 **Delete model**，再点击 **Confirm?**，即可从 LoRA Manager 中删除该版本。此操作会更改你的本地库；请仔细核对确认提示。

![Model Versions 对话框，包含 Select All、Download Selected、Mark downloaded 和 Delete model 操作](./wiki-images/civitai-model-versions-dialog.png)

#### Download via LM

在模型页上选择一个版本，然后点击 **Download via LM**。按钮可能变为 **Adding to queue…**、**Queued in LM**、**Paused in LM**、**Downloading…**、**In LoRA Manager** 或 **Download other files via LM** 等状态。

![Civitai 模型页中的版本控件和 Download via LM](./wiki-images/civitai-model-page-download.jpg)

当版本包含多个文件时，可使用 **Select Model File** 选择要加入队列的文件。已在库中或已处于活动/排队状态的文件会被标记，并在可行时禁用。如果你有意下载另一个文件或变体，库中已有的其他版本仍可选择。

CivArchive 也支持库内状态和由 LoRA Manager 管理的下载，但其卡片和模型页不会提供 Civitai 的全部队列状态和多文件选择行为。

#### 支持的模型类型

支持的下载包括 LoRA/LyCORIS/LoCon/DoRA、Checkpoint、Embedding/Textual Inversion、Workflow、Wildcard，以及受支持的 Other Models，例如 VAE、Upscaler、Text Encoder、CLIP/CLIP Vision 和 ControlNet。

**Hypernetwork**、**Poses** 和 **Aesthetic Gradient** 资源不受支持。启用其他库文件夹也不会让这些类型变为可下载。

### 下载与队列

打开 **Downloads** 可管理活动下载、队列和历史记录。

![LM Civitai Extension 的 Downloads 标签页，包含队列和历史记录控制](./wiki-images/lm-extension-download-queue.png)

- 设置 **Max Concurrent Downloads** 控制并行传输数。
- 使用工具栏暂停/恢复整个队列、重试失败或已取消的项目，或清除已完成的历史记录。
- 活动项目支持暂停/恢复、取消和 **ReQueue**。ReQueue 会保留可用的部分进度，并将项目放回队列。
- 排队中的项目可以移到顶部或末尾，也可以取消。
- 历史项目可以重试或删除。破坏性操作需要再次点击确认。

队列在浏览器重启后仍会保留，并与兼容的后端同步。在 LoRA Manager Web UI 中发起的受支持版本下载也可以交由扩展队列处理。

<details>
<summary><strong>限流与队列/历史记录重置</strong></summary>

当 Civitai 返回兼容的限流响应时，扩展会暂停受影响的下载，显示自动恢复倒计时，并在冷却结束后恢复。这与手动暂停队列不同。

已完成的历史记录可包含版本、文件大小、状态和完成时间。

在 **Settings → Data Management** 下，**Reset Queue** 会移除待处理的队列条目，但不会停止正在进行的下载。**Reset History** 会移除下载历史。两者都需要再次确认，且无法撤销。**Include 'already exists' errors when clearing** 控制清除时是否将这些失败的“已存在”历史条目与已完成项目一并移除。

</details>

### Required Components

在受支持的 Civitai 模型版本上，展开 **Required Components**，然后点击 **Download All via LM**。这会打开 **Select components to download**，而不是立即下载全部内容。

检查关联组件和捆绑文件，然后点击 **Download Selected**。已在库中的条目默认不勾选；不受支持或不可用的条目会说明无法加入队列的原因。

VAE、Text Encoder、CLIP Vision、ControlNet 和 Upscaler 等组件需要兼容的后端。请在 **LoRA Manager → Settings → Library** 中启用 Other Models，启用对应子类型，并为其配置默认文件夹。详见[模型库](./Model-Library)。

### Workflow 与 Wildcard

受支持的模型卡片、模型页和图片资源可将 Civitai 和 CivArchive 的 Workflow 资源下载到 LoRA Manager 的 Workflow Library。请先启用 **Workflow Management** 并配置 **Workflow Library Folder**。详见 [Workflow Library](./Workflow-Library)。

Wildcard 资源可下载到 Wildcard Library。请先启用 **Wildcard Resource Management** 并配置 **Wildcard Library Folder**。支持 ZIP、TXT、YAML 和 JSON 格式的 Wildcard 文件；压缩包不会被解压。

某些后端可以接收 Wildcard 下载，但无法在卡片或版本处提供交互式库状态。此时请使用模型页上的 **Download via LM**，而不要依赖版本对话框。

### 图片与 Recipe

在受支持的 Civitai 图片页上，**Resources Used** 会显示所引用资源的库内状态。可用资源可单独加入队列，包括受支持的 Other Models、Workflow 和 Wildcard。

点击 **Import as Recipe** 可将图片保存为 LoRA Manager Recipe。扩展会收集可用资源、提示词、生成参数、权重、标签和来源信息。导入后，图片会显示为 **Already in Recipe Library**。详见 [Recipe 指南](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager)。

![Civitai 图片页的 Generation data 面板，显示资源库内状态和提示词控件](./wiki-images/civitai-image-generation-panel.jpg)

受支持的 Civitai 图片卡片（包括图片网格、帖子、合集和用户图片列表）也可显示 Recipe 状态并支持一键导入。**Show indicators on image cards** 控制此行为。**Show indicators on model gallery images** 单独控制模型版本图片库中的 Recipe 指示器。

Genur.art 列表卡片可显示对应 Civitai 图片的 Recipe 状态，并提供一键导入。

<details>
<summary><strong>Recipe 自动下载与重新导入</strong></summary>

在 **Settings → Import as Recipe** 下，可选择成功导入后是否自动将以下内容加入队列：

- 缺失的 LoRA/LyCORIS。
- 缺失的 Checkpoint。
- 缺失的 VAE、Upscaler、Text Encoder、CLIP Vision 和 ControlNet 文件。

自动选项不包含 Workflow 或 Wildcard；需要时请在 **Resources Used** 中单独下载。

当你从 LoRA Manager 重新导入受支持的 Recipe 时，扩展可从来源图片页获取更完整的生成数据。为此它可能会在后台临时打开一个 Civitai 标签页，并且只会关闭自己打开的标签页。

</details>

### 将图片数据发送到 ComfyUI

在受支持的 Civitai 图片页上，**Prompt**、**Negative prompt** 和 **Other metadata** 旁的发送图标可将数据传输到当前打开的 ComfyUI 工作流：

- **Send prompt to ComfyUI workflow** 会替换兼容目标节点中的文本。
- **Send negative prompt to ComfyUI workflow** 对负面提示词执行相同操作。
- **Send generation params to ComfyUI workflow** 会将 seed、steps、CFG、sampler 和 scheduler 等受支持的参数映射到生成参数目标节点。

如果有多个可用目标，请在 **Select target node** 下选择一个，或使用 **Send to All**。必须已经打开兼容的工作流，且其中包含合适的目标节点。当不存在匹配的控件时，部分参数可能会被跳过。工作流设置详见 [ComfyUI Integration](./ComfyUI-Integration)。

### CivArchive 与已移除的模型

在 CivArchive 模型页上，原生下载操作可打开 **Download Options**：

- **Use Lora Manager** 通过 LoRA Manager 将该模型加入队列。
- **Direct Download** 使用 CivArchive 的常规下载。
- **Remember my choice** 会复用所选模式。如果希望每次都选择，请不要勾选。

![CivArchive 的 Download Options，包含 Use Lora Manager 和 Direct Download](./wiki-images/civarchive-download-options-menu.jpg)

如果模型已从 Civitai 移除或不可用，受支持的页面可提供 **Open in CivArchive**。在扩展弹窗的下载历史中，点击缩略图会打开 Civitai；**Alt+click** 则会打开对应的 CivArchive 页面。

## 高级与参考

以下选项并非基本设置所必需。展开条目查看详情。

<details>
<summary><strong>远程访问、反向代理与 SSH</strong></summary>

如需加固，可在后端前部署 nginx、Caddy 或 Traefik 等 TLS 终结反向代理，并使用 `https://` 地址。代理还可以强制 **mTLS**：将客户端证书导入浏览器，在浏览器标签页中打开一次 `https://<host>:<port>/`，并在提示时选择证书。之后浏览器可在扩展请求中复用该选择。代理的服务端证书必须受到浏览器信任。

如果不希望直接暴露后端，SSH 端口转发仍然有用：

```bash
ssh -N -T -L 127.0.0.1:8188:127.0.0.1:8188 user@REMOTE.HOST
```

第一个 `8188` 是扩展使用的本地端口；第二个是远程机器上 LoRA Manager 的端口。确认隧道可用后，如需让 SSH 在后台运行，可添加 `-f`。

也可以使用 [`socat`](https://www.dest-unreach.org/socat/)：

```bash
socat TCP-LISTEN:8188,bind=127.0.0.1,fork TCP:REMOTE.IP.ADDRESS.HERE:8188
```

感谢 **Temikus** 分享 `socat` 方案。

</details>

<details>
<summary><strong>后端版本兼容性</strong></summary>

| 功能 | 最低 LoRA Manager 版本 | 附加要求 |
| --- | --- | --- |
| 核心扩展集成 | 1.1.4 | — |
| 通过扩展重新导入 Recipe | 1.2.2 | 兼容的来源图片/页面 |
| Other Models 下载 | 1.2.3 | 启用对应模型类型并配置其文件夹 |
| 捆绑的 Required Components 路由 | 1.2.6 | 在适用的情况下支持 Other Models |
| Workflow 下载 | 1.2.8 | **Workflow Management** 和 **Workflow Library Folder** |
| Wildcard 下载 | 1.3.1 | **Wildcard Resource Management** 和 **Wildcard Library Folder** |

某项功能可能需要比核心集成更新的后端。后端过旧不会阻止无关的受支持功能正常工作。

</details>

<details>
<summary><strong>创作者页批量下载</strong></summary>

在受支持的 Civitai 创作者页上，点击 **Batch download**。该对话框可分步加载创作者的作品目录，并提供：

- **Model type**、**Base model** 和 **Availability** 筛选项。**Availability** 默认为 **Not in library**。
- 分类筛选标签，可切换 **Match selected** 或 **Exclude selected** 行为。
- **Tag keyword** 筛选。
- **Select All**、**Clear All** 和 **Load all**。
- 选择计数和 **Download selected** 操作。

加入队列前请核对所选内容。当前选择仅代表已加载且符合筛选条件的模型。

</details>

<details>
<summary><strong>显示、快捷键与浏览偏好</strong></summary>

在 **Settings → Model Display Settings** 下：

- **Hide models already in library** 会在 Civitai 模型浏览页面隐藏本地已有模型。
- **Hide model versions already been downloaded** 会隐藏对应版本此前已下载的版本卡片。

在 Windows/Linux 上按 **Ctrl+Shift+H**，或在 macOS 上按 **Command+Shift+H**，可切换第一个选项。可在浏览器的扩展快捷键页面自定义快捷键。

在 **civitai.red** 上，扩展的 **Mode** 切换器提供 **SFW**、**NSFW** 和 **ALL** 三种浏览级别预设。

</details>

<details>
<summary><strong>自动整理模型</strong></summary>

**Downloads → Auto Organize Models** 可根据你的 LoRA Manager 设置重新整理现有的 **LoRA**、**Checkpoint** 或 **Embedding**。

此功能会移动本地文件。在点击 **Start Organization** 和 **Confirm & Start** 之前：

- 先用小批量数据试用 LoRA Manager 的批量自动整理功能。
- 让活动和排队中的下载完成或将其清除；整理要求队列空闲。
- 整理进行期间不要再次启动整理。

整理期间会阻止新的下载，且操作开始后无法取消。进度会统计已处理、已移动、已跳过和失败的项目。发生失败时，可通过 **Download Full Report** 保存详细报告。

</details>

<details>
<summary><strong>下载文件的保存位置</strong></summary>

扩展将下载任务交给 LoRA Manager，由后者应用自身的默认根目录、Download Root Rules、路径模板和文件名模板。

请在 LoRA Manager 中配置这些规则，无需为扩展维护单独的路径映射文件。详见[下载与整理模型](./Downloading-and-Organizing-Models)。

</details>

## 故障排查

<details>
<summary><strong>状态点不是绿色</strong></summary>

- 确认 LoRA Manager 正在运行，且地址和端口正确。
- 在同一设备的普通浏览器标签页中测试该地址。
- 检查防火墙和反向代理路由。
- 对于远程后端，再次点击 **Apply** 并批准浏览器的主机权限请求。
- 使用 HTTPS 时，请在重试前验证证书以及代理认证配置。

</details>

<details>
<summary><strong>按钮或指示器消失</strong></summary>

扩展更新后，请重新加载受支持的 Civitai、CivArchive 或 Genur.art 标签页。如果问题仍然存在，请打开 **Help → Version Information**，检查后端是否过旧。网站布局变化也可能影响注入的控件；寻求帮助时，请提供可复现的页面 URL。

</details>

<details>
<summary><strong>无法下载某种模型类型</strong></summary>

- 对于 Other Models，请同时启用 Other Models 管理和对应子类型，然后配置其默认根目录。
- 对于 Workflow 或 Wildcard，请启用对应的管理选项，并配置相应的库文件夹。
- 更改后端设置后，如版本对话框中可用，请点击 **Retry**。
- 查看高级与参考中的 **后端版本兼容性** 表。**Hypernetwork**、**Poses** 和 **Aesthetic Gradient** 资源仍不受支持。

</details>

<details>
<summary><strong>Recipe 导入或重新导入不完整</strong></summary>

确保来源页面提供生成数据和至少一种受支持的资源。请在来源使用的同一 Civitai 域名上登录，并检查你的浏览级别设置是否允许该图片。付费内容或提前访问资源仍需具备相应的 Civitai 访问权限。

</details>

<details>
<summary><strong>远程地址被拒绝</strong></summary>

仅使用 `host`、`host:port` 或 `https://host[:port]`。移除 URL 路径、凭据和不受支持的协议。如果在浏览器设置中撤销了权限，请在更正地址后再次点击 **Apply**。

</details>

## 隐私与安全

根据你使用的功能，扩展会与以下对象通信：

- 受支持的 Civitai 和 CivArchive 页面、Genur.art 及其所需服务。
- 你配置的本地或远程 LoRA Manager 后端和 LoRA Manager Web UI。
- 用于许可证服务的 `https://willmiao.shop`。

扩展不包含分析或广告追踪器。请通过上方的官方 Chrome Web Store 链接或经 Mozilla 审核的 Firefox 链接安装，以获得经过审核的构建版本。远程后端访问使用浏览器主机权限，允许你控制扩展可以联系的源（origin）。

请仔细检查浏览器权限提示，在不可信网络上使用 HTTPS，并且不要将未加保护的 LoRA Manager 后端直接暴露到公网。

## 支持

- [常见问题](./FAQ-(Frequently-Asked-Questions))
- [故障排查](./Troubleshooting-Tips)
- [扩展发布记录](https://github.com/willmiao/lm-civitai-extension-firefox/releases)
- [English guide](./LoRA-Manager-Civitai-Extension-(Chrome-Extension))

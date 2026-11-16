# LM Civitai 浏览器扩展

**LM Civitai Extension** 将 Civitai、CivArchive 与你的 LoRA Manager 后端连接起来，在支持的页面上提供库内状态、下载、Recipe 导入和 Workflow 下载入口。

扩展是可选组件；核心 LoRA Manager 应用和 ComfyUI 自定义节点不依赖扩展。

![Civitai 模型页](./wiki-images/civitai-models-page.png)

## 安装

| 浏览器 | 安装方式 |
| --- | --- |
| Google Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm) |
| Microsoft Edge、Brave、Opera | 通过浏览器的 Chrome 扩展兼容机制安装 Chrome Web Store 版本 |
| Firefox | [经 Mozilla 审核的 XPI](https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi) |

新安装可获得 **7 天全功能试用**。试用期结束后，需要有效的 Supporter 许可证才能继续使用。月度支持者和符合条件的一次性捐赠者可按支持计划获得许可证。

## 连接 LoRA Manager

打开扩展设置，修改 **LoRA Manager 地址**，然后点击 **Apply**。

- 只填写 `8188` 等端口号时，连接本机 `127.0.0.1` 的对应端口。
- 填写 `host:port` 可连接局域网或其他主机，例如 `192.168.1.10:8188` 或 `comfy.lan:8188`。
- 填写 `https://host[:port]` 可连接 HTTPS 反向代理，并可配合代理自身的认证机制。例如云服务可能提供 `https://<pod-id>-8188.proxy.runpod.net` 这样的地址。

首次保存非本机地址时，浏览器会请求访问该主机的权限。拒绝授权后，扩展无法连接该地址。

连接正常时，扩展状态会显示已连接的后端。LoRA Manager 服务必须正在运行，并且运行浏览器的设备能够访问该服务。

如需加固，可在后端前部署 nginx、Caddy、Traefik 等 TLS 终结反向代理，并使用 `https://` 地址。代理还可以强制 **mTLS**：将客户端证书导入浏览器，在浏览器标签页中打开一次 `https://<host>:<port>/`，并在提示时选择证书。随后浏览器可在扩展请求中复用该选择。代理的服务端证书必须受到浏览器信任。

旧版扩展若仅支持本机地址，可以使用本地隧道。如果不希望直接暴露后端，SSH 端口转发在当前版本中仍然有用：

```bash
ssh -N -T -L 127.0.0.1:8188:127.0.0.1:8188 用户名@远程主机
```

第一个 `8188` 是扩展连接的本地端口；第二个是远程机器上的 LoRA Manager 端口。确认隧道可用后，可添加 `-f` 让 SSH 在后台运行。

也可以使用 [`socat`](https://www.dest-unreach.org/socat/)：

```bash
socat TCP-LISTEN:8188,bind=127.0.0.1,fork TCP:远程IP地址:8188
```

感谢 **Temikus** 分享 `socat` 方案。

## 模型状态与下载

在支持的 Civitai、CivArchive 页面中，扩展可以显示：

- 模型或版本是否已存在于 LoRA Manager 库中。
- 由 LoRA Manager 管理的排队、暂停、下载进度和已入库状态。
- 模型页及支持的模型卡片上的 **Download via LM** 按钮。
- 版本和文件选择；支持时可选择一个版本的多个文件。

已在库中或已排队/下载的文件会显示状态，并在可选时避免重复加入队列。下载队列支持并行任务，并可在浏览器重启后恢复。

CivitAI 对兼容队列触发限流时，扩展可在冷却期间自动暂停，之后自动恢复。这需要 LoRA Manager 后端提供结构化的限流响应。

## Required Components 批量下载

在支持的模型版本中，Required Components 区域的 **Download All via LM** 可将关联组件和捆绑文件加入队列。

VAE、Text Encoder 等组件需要兼容的 LoRA Manager 后端，并启用、配置对应的 Other Models 目录。详见[模型库](./Model-Library)。

## 创作者页批量下载

支持的创作者页面可批量加入下载队列。可通过 Civitai 分类和标签 include/exclude 条件筛选需要下载的模型。

## 隐藏已入库模型

在扩展设置中启用 **Hide models already in library (Beta)**，或使用快捷键：

- Windows/Linux：**Ctrl+Shift+H**
- macOS：**Command+Shift+H**

## 图片资源与 Recipe

支持的图片页面会在 Resources Used 区域显示引用资源的库内状态。

扩展可以：

- 将图片导入为 LoRA Manager Recipe。
- 将图片引用的缺失 LoRA、Checkpoint 和支持的 Other Models 加入下载队列。
- 在公开图片元数据不完整时，利用页面 generation data 改进 Recipe 导入和重新导入。

详见 [Recipe 指南](./Recipes-Feature-Tutorial-–-ComfyUI-LoRA-Manager)。

![Civitai 图片页](./wiki-images/civitai-image-page.jpg)

## Workflow 下载

支持的模型卡片、模型页和图片资源可将 Civitai、CivArchive Workflow 下载到 LoRA Manager 的 Workflow Library。

需要满足：

- LoRA Manager 1.2.8 或更新版本，或兼容的更新后端。
- 已启用 **Workflow Management**。
- 已配置 **Workflow Library Folder**。

详见 [Workflow Library](./Workflow-Library)。

## 下载整理规则

扩展将下载任务交给 LoRA Manager，由后者应用默认根目录、Download Root Rules、路径模板和文件名模板。

这些规则统一在 LoRA Manager 中配置，不再需要为扩展维护单独的路径映射文件。详见[下载与整理模型](./Downloading-and-Organizing-Models)。

## 隐私与安全

扩展会与以下服务通信：

- 你访问的 Civitai、CivArchive 页面及其所需服务。
- 你配置的本地或远程 LoRA Manager 后端。
- 用于许可证验证的 `https://willmiao.shop`。

扩展不包含分析或广告追踪器。远程后端访问使用浏览器主机权限，由你批准扩展可以联系的主机。

请仔细检查浏览器权限提示，在不可信网络上使用 HTTPS，不要将未加保护的 LoRA Manager 后端直接暴露到公网。

## 获取帮助

- [常见问题](./FAQ-(Frequently-Asked-Questions))
- [故障排查](./Troubleshooting-Tips)
- [扩展发布记录](https://github.com/willmiao/lm-civitai-extension-firefox/releases)
- [English guide](./LoRA-Manager-Civitai-Extension-(Chrome-Extension))

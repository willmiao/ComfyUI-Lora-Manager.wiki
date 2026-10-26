# 总览

**LoRA Manager 浏览器插件**，旨在与 [LoRA Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) 完美集成，让你在浏览 [Civitai](https://civitai.com) 时获得最佳的体验。

通过这款插件，你可以：

✅ 立即查看哪些模型已存在于本地库中  
✅ 一键下载新模型  
✅ 使用下载队列和并行下载高效管理任务  
✅ 自动将下载的模型按照你的自定义规则整理入库  

![Civitai 模型页](./wiki-images/civitai-models-page.png)

**最新更新：**  
现已支持在 [CivArchive](https://civarchive.com/)（原 CivitaiArchive）网站上浏览并显示模型状态。

![CivArchive 模型页](./wiki-images/civarchive-models-page.png)

---

# 安装指南

## 支持的浏览器与安装方式

| 浏览器              | 安装方式                                                                 |
|----------------------|--------------------------------------------------------------------------|
| **Google Chrome**    | [Chrome Web Store 安装链接](https://chromewebstore.google.com/detail/capigligggeijgmocnaflanlbghnamgm?utm_source=item-share-cb) |
| **Microsoft Edge**   | 通过 Chrome Web Store 安装（完全兼容）                                   |
| **Brave 浏览器**     | 通过 Chrome Web Store 安装（兼容）                                       |
| **Opera**            | 通过 Chrome Web Store 安装（兼容）                                       |
| **Firefox**          | [📦 下载并安装 Firefox 版扩展（已通过 Mozilla 审核）](https://github.com/willmiao/lm-civitai-extension-firefox/releases/latest/download/extension.xpi) |

> 💡 提示：在 Edge、Brave 等浏览器中，如无法直接安装，请在打开 Chrome 扩展商店页面后点击「获取扩展」，再允许「来自其他商店的扩展」，即可正常添加。

---

# 使用说明

安装完成后，你将自动获得 **7 天完整体验试用期**，可使用全部功能。

当插件正确安装并验证许可证后：

- 打开 **Civitai**，你将看到模型卡片上新增的视觉标记：
  - ✅ 表示该模型已存在于你的本地库中  
  - ⬇️ 表示可以一键下载的模型版本  

点击下载按钮即可将该模型添加至下载队列。  
同时支持最多 **5 个模型并行下载**。

### 标记将出现在以下页面中：

- 首页推荐模型  
- 模型浏览页  
- 创作者主页（若创作者公开模型）  
- 模型详情页的推荐资源区  

### 模型版本页的按钮说明

在模型详情页中，每个版本按钮旁都会显示是否已在本地存在。  
点击下载按钮时，会弹出下拉选项：

- 通过 **LoRA Manager** 下载  
- 通过 **浏览器原生下载**  

你可勾选「记住我的选择」，稍后可在扩展设置中修改。

![模型页示例](./wiki-images/civitai-model-page.png)

### 新增：图片页资源标记（2025-08-05）

现在图片页中的「使用资源」部分也会显示是否已在本地库中。  
即将上线：「一键导入图片为配方」功能。

![图片页示例](./wiki-images/civitai-image-page.jpg)

---

# 模型下载位置与设置说明

要使用**一键下载功能**，请先在 LoRA Manager 中配置：

- **默认 LoRA 根目录**  
- **默认 Checkpoint 根目录**

配置完成后，下载的模型将自动存放至：

```
<Default_Models_Root>/<Base_Model>/<First_Tag>
```


### 路径自定义更新（2025-07-21）

夜间版本新增了默认路径自定义功能，  
你可在设置中调整模型的保存位置，下载路径与 LM 完全一致。

![路径自定义示例](./wiki-images/default-path-customization.png)

---

# 后端地址配置

如果你的 **ComfyUI 或 LoRA Manager** 后端使用的端口不是默认的 **8188**，  
请打开扩展设置，修改 **LoRA Manager 地址** 字段并点击 **Apply**。

该字段接受 `host:port` 格式（如 `192.168.1.10:8188`）。  
只填数字会被视为 `127.0.0.1` 上的端口，与之前的行为完全一致。

配置完成后，扩展顶部会显示：

> ✅ 已连接到 LoRA Manager（地址 xxxx）

---

# 进阶用法

## 连接远程 LoRA Manager

如果 LoRA Manager 运行在另一台设备上（比如局域网内的专用 GPU 主机），现在可以直接填写它的地址：

1. 打开扩展设置，将 **LoRA Manager 地址** 设为 `host:port`，例如 `192.168.1.10:8188` 或 `comfy.lan:8188`。
2. 点击 **Apply**。浏览器会请求访问该主机的权限（`http://<host>/*`，覆盖该主机的任意端口），点击允许。
3. 状态指示灯变绿：`已连接到 LoRA Manager（地址 192.168.1.10:8188）`。

权限按主机逐一授予，且仅在你填写远程地址时才会请求——扩展在安装时不需要任何宽泛的网络权限，默认仍然是 `127.0.0.1:8188`。

> **安全提示：** LoRA Manager 的 API 是无认证的明文 HTTP。请只把扩展指向你信任的网络中的机器（比如自己的局域网）。

**HTTPS（通过反向代理实现 TLS / mTLS）**

如果你在 backend 前面架了 TLS 终结反代（nginx、Caddy、Traefik 等），地址直接填 https 形式：`https://comfy.lan`（端口默认 `443`）或 `https://comfy.lan:8443`。反代负责终结 TLS，再以明文 HTTP 转发给后端主机上的 LoRA Manager。

这种方式同样支持 **mTLS**：在反代上配置要求客户端证书，把客户端证书导入浏览器，然后在浏览器 tab 里**打开一次** `https://<host>:<port>/` 并在弹框中选择证书。证书选择框只会对 tab 里的请求弹出（扩展后台请求不会触发），但浏览器会按 host:port 缓存你的选择，扩展之后会静默复用。反代的服务端证书必须被浏览器信任（导入你自己的 CA，或使用受信任的证书）。

**替代方案：端口转发**

端口转发依然可用。如果你希望流量被加密和认证（SSH），或者使用的是旧版本扩展，这仍是不错的选择。  
以下两种方式都会把本地端口转发到远程 LoRA Manager，扩展仍然连接 `127.0.0.1:8188`。

**方式一：SSH 隧道（推荐）**

在运行浏览器的电脑上执行：

```
ssh -N -T -L 127.0.0.1:8188:127.0.0.1:8188 用户名@远程主机
```

- 将 `用户名@远程主机` 替换为登录 LoRA Manager 所在机器的 SSH 账号
- 第一个 `8188` 是扩展连接的本地端口；第二个 `8188` 是远程机器上 LoRA Manager 的端口，如不同请修改
- `-N` 表示不执行远程命令，`-T` 表示不分配终端；隧道验证可用后，可加 `-f` 让其在后台运行
- 前提是你已经能通过 SSH 登录远程机器；SSH 会加密并认证流量

**方式二：`socat`**

也可以使用 `socat`：在运行浏览器的电脑上安装 [`socat`](https://www.dest-unreach.org/socat/) 后执行：

```
socat TCP-LISTEN:8188,bind=127.0.0.1,fork TCP:远程IP地址:8188
```


- 将 `远程IP地址` 替换为 LoRA Manager 所在机器的 IP  
- 如端口不同，请相应调整

无论用哪种方式，扩展依然连接本地 `127.0.0.1:8188`，  
流量则自动转发到远程主机。

> 感谢用户 **Temikus** 提供 `socat` 方案！

---

# 开发路线图

该扩展将与 **LoRA Manager** 持续同步更新，  
计划新增功能包括：

- [x] 支持更多模型类型（如 embeddings）  
- [ ] 一键导入配方（Recipe Import）  
- [x] 图片页「使用资源」区显示本地状态  
- [x] 一键自动整理模型  

**更多功能计划中，感谢持续支持！**

---

# Afrog 支持星球 PoC 自动更新功能 ⚡️

## ✨ 功能简介

> **“启动即最新，扫描即实战”**
>
> Afrog v3 内置了 **“星球精选 PoC” 自动更新客户端**。只需配置一次星球专属 License，Afrog 在启动时会自动挂载并更新星球最新发布的高危漏洞 PoC。
> 告别手动下载与解压，让你的漏洞情报库始终保持最新。

---

## 🚀 新手配置指南

只需两步，即可开启自动更新之旅。

### 第一步：准备 License

1. **获取 License**：加入知识星球，获取你的专属 **License Key**（同步精选 PoC 的唯一凭证，请妥善保管）。
2. **确认 Afrog 版本**：建议使用最新版 Afrog（`afrog -v` 查看版本），v3 及之后版本已内置星球 PoC 客户端。

### 第二步：修改配置文件

使用文本编辑器打开 Afrog 的主配置文件：

📂 `~/.config/afrog/afrog-config.yaml`

找到或新增 `curated:` 模块，并参照注释修改 **必填项**：

```yaml
curated:
  # [必填] 功能总开关 (建议设为 auto)
  # auto: 自动检测，只要配置正确即开启
  # on: 强制开启
  # off: 关闭此功能
  enabled: "auto"

  # [可选] 自动更新开关 (默认 true)
  # 开启后，后台会静默检测更新（默认间隔约 6 小时），不影响扫描速度
  auto_update: true

  # [必填] 星球 PoC 服务端地址（由作者提供）
  # 如无特殊指引，请保持文档给出的默认值
  endpoint: "https://your-curated-endpoint"

  # [必填] 你的星球专属 License Key
  # 复制粘贴你的 Key，不要有多余空格
  license_key: "LIC_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"

  # [可选] 通道选择，例如 stable / beta
  channel: "stable"

  # [可选] 加载超时时间 (默认 10)
  # 如果网络环境较差，建议改为 20 或 30
  timeout_sec: 10
```

#### 📝 配置项速查表

| 配置项          | 必填 | 作用详解                                                                 |
| :-------------- | :--: | :----------------------------------------------------------------------- |
| **`enabled`**   | ✅  | 控制是否加载星球 PoC。`auto` 模式最智能，推荐使用。                      |
| **`license_key`** | ✅ | **鉴权核心**。只有填入正确的 Key，才能拉取到星球精选 PoC。              |
| **`endpoint`**  | ✅  | 星球 PoC 服务端地址，一般由作者统一给出，无需频繁修改。                  |
| `auto_update`   | ❌  | 设为 `true` 即可享受“无感更新”。                                         |
| `channel`       | ❌  | 指定更新通道（如 `stable`、`beta`），用于控制拉取哪一类 PoC 版本。       |
| `timeout_sec`   | ❌  | 控制与星球服务器通讯的超时时间，防止网络波动卡住扫描。                   |

---

## ⚡️ 如何使用

### 1. 无感日常使用

配置完成后，不需要学习新命令，像往常一样使用 Afrog 即可：

```bash
afrog -t http://example.com
```

**你会发现：**
- Afrog 启动时会自动尝试挂载星球 PoC 目录（`~/.config/afrog/pocs-curated`）。
- 扫描任务中会自动包含最新的星球精选 PoC。
- 一切都在后台自动完成，无需人工干预。

### 2. 强制立即更新

默认情况下，程序每 **6 小时** 检测一次更新。如果你刚在星球看到发布了紧急 0day 漏洞 PoC，不想等待，可以使用命令行强制更新：

```bash
# 强制检查更新并开始扫描
afrog -t http://example.com --curated-force-update
```

或者仅做更新检查（不扫描）：

```bash
afrog --curated-force-update
```

### 3. 临时关闭

如果某次任务只想使用开源 PoC，无需修改配置文件，只需加一个参数：

```bash
afrog -t http://example.com --curated off
```

---

**🎉 现在，尽情享受 Afrog + 星球精选 PoC 带来的极致漏洞探测体验吧！**

# Afrog 支持星球PoC自动更新功能 ⚡️

## ✨ 功能简介

> **“启动即最新，扫描即实战”**
>
> Afrog v3 正式引入 **“星球精选 PoC”自动更新** 功能。只需配置一次星球专属 License，Afrog 即可在启动时 **全自动、静默同步** 星球最新发布的高危漏洞 PoC。
> 告别繁琐的手动下载与解压，让你的漏洞情报库实现毫秒级跟进，真正做到丝滑无感体验。

---

## 🚀 新手配置指南

只需两步，即可开启自动更新之旅。

### 第一步：准备核心程序与 License

1.  **获取 License**：加入知识星球，获取你的专属 **License Key**（这是同步精选 PoC 的唯一凭证，请妥善保管）。
2.  **下载核心程序**：在星球内下载 `afrog-curated` 客户端程序（请根据你的操作系统选择对应版本）。
3.  **放置程序**：建议将下载好的程序文件放入 Afrog 配置文件目录下的 `bin` 文件夹中。
    *   **macOS/Linux**: `~/.config/afrog/bin/afrog-curated` (记得赋予执行权限 `chmod +x`)
    *   **Windows**: `C:\Users\你的用户名\.config\afrog\bin\afrog-curated.exe`

### 第二步：修改配置文件

使用文本编辑器打开 Afrog 的主配置文件：
📂 `~/.config/afrog/afrog-config.yaml`

找到 `curated:` 模块（如果没有请手动复制以下内容），并参照注释修改 **必填项**：

```yaml
curated:
  # [必填] 功能总开关 (建议设为 auto)
  # auto: 自动检测，只要 bin 文件存在且 License 正确即开启
  # on: 强制开启
  # off: 关闭此功能
  enabled: "auto"

  # [可选] 自动更新开关 (默认 true)
  # 开启后，后台会静默检测更新（默认间隔 6 小时），不影响扫描速度
  auto_update: true

  # [必填] afrog-curated 核心程序绝对路径
  # "~" 代表用户主目录，Windows 下也支持此写法
  bin: "~/.config/afrog/bin/afrog-curated"

  # [必填] 你的星球专属 License Key
  # 复制粘贴你的 Key，不要有多余空格
  license_key: "LIC_xxxxxxxxxxxxxxxxxxxxxxxxxxxx"

  # [可选] 加载超时时间 (默认 10)
  # 如果网络环境较差，建议改为 20 或 30
  timeout_sec: 10
```

#### 📝 配置项速查表

| 配置项 | 必填 | 作用详解 |
| :--- | :---: | :--- |
| **`enabled`** | ✅ | 控制是否加载星球 PoC。`auto` 模式最智能，推荐使用。 |
| **`license_key`** | ✅ | **鉴权核心**。只有填入正确的 Key，才能拉取到星球精选 PoC。 |
| **`bin`** | ✅ | 告诉 Afrog 去哪里调用 `afrog-curated` 程序。路径错误会导致加载失败。 |
| `auto_update` | ❌ | 设为 `true` 即可享受“无感更新”。 |
| `timeout_sec` | ❌ | 控制与星球服务器通讯的超时时间，防止网络波动卡住扫描。 |

---

## ⚡️ 如何使用

### 1. 无感日常使用

配置完成后，不需要学习新命令，像往常一样使用 Afrog 即可：

```bash
afrog -t http://example.com
```

**你会发现：**
*   Afrog 启动时会自动挂载星球 PoC 目录。
*   扫描任务中会自动包含最新的星球精选 PoC。
*   一切都在后台自动完成，无需人工干预。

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

**🎉 现在，尽情享受 Afrog 带来的极致漏洞探测体验吧！**
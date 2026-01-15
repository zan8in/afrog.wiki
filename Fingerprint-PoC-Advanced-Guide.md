# Afrog 指纹 PoC 进阶教程：巧用“机会主义”模式 (Opportunistic)

你好！在掌握了[基础教程](./Fingerprint-PoC-Writing-Guide.md)之后，你已经学会了如何让 Afrog **“不见兔子不撒鹰”**（只对识别出的目标跑脚本）。

但有时候，Afrog 太“老实”也不是好事。今天我们来讲讲进阶玩法：**如何防止因为指纹没识别出来而导致的漏报？**

这就是我们要学的 **`requires-mode: opportunistic`**（机会主义模式）。

---

## 1. 痛点：太老实会导致“漏报”

回想一下默认的 **Strict (严格)** 模式是怎么工作的：

> **场景**：你写了一个“Nacos 弱口令”脚本，设置了 `requires: [nacos]`。
> 
> **情况 A**：目标指纹识别为 `nacos`。 -> **执行脚本** ✅
> **情况 B**：目标指纹识别为 `jenkins`。 -> **不执行** （因为不匹配） ✅
> **情况 C**：目标是一个改了源码的 Nacos，**指纹没识别出来**（Unknown）。 -> **不执行** ❌ **(漏报了！)**

在 **情况 C** 中，因为指纹规则不够全，Afrog 没认出它是 Nacos，结果就直接跳过了弱口令检测。这对于高安全性要求的扫描来说，是不可接受的。

---

## 2. 什么是“机会主义” (Opportunistic)？

为了解决上面的漏报问题，我们引入了 `opportunistic` 模式。

用一句大白话解释它就是：
**“只要没证据证明我跑错了，那我就跑跑看。”**

它的逻辑是这样的：

1.  **如果指纹匹配**（比如识别出 Nacos）：**执行**。（和严格模式一样）
2.  **如果指纹明确不匹配**（比如识别出是 Jenkins）：**不执行**。（避免乱打，节省时间）
3.  **如果没识别出指纹**（未知目标）：**执行！**（这就是它“鸡贼”的地方：万一它是呢？）

---

## 3. 实战对比：Strict vs Opportunistic

我们用一个 **Tomcat 漏洞** 为例。

| 目标情况 | Strict (默认模式) | Opportunistic (机会主义模式) |
| :--- | :--- | :--- |
| **明确是 Tomcat** | ✅ 跑 | ✅ 跑 |
| **明确是 Nacos** | ❌ 跳过 (省时间) | ❌ 跳过 (省时间) |
| **啥指纹也没扫出来** | ❌ **跳过** (可能漏报) | ✅ **跑** (宁可错杀，不可放过) |

---

## 4. 什么时候该用它？

既然它这么好，为什么不默认开启？
因为它会**牺牲速度**。如果你的目标列表里有一大堆无法识别的网站，Opportunistic 模式会对它们都跑一遍脚本。

**建议使用场景：**

1.  **指纹特征很难写全的组件**：比如 Spring Boot、Shiro，它们的特征千变万化，很容易漏识别。
2.  **中低成本的 Payload**：发一个包就能测出来的漏洞，多跑几次也无所谓。
3.  **你极其痛恨漏报**：哪怕扫描慢一点，我也要把所有可能的漏洞都过一遍。

---

## 5. 怎么写？(手把手代码)

非常简单，只需要在 `info` 下面多加一行 `requires-mode: opportunistic`。

**示例：一个“宁可错杀”的 Tomcat 漏洞脚本**

```yaml
id: tomcat-vulnerability-check

info:
  name: Tomcat Vulnerability
  author: yourname
  severity: high
  
  # 1. 依赖 tomcat 指纹
  requires: [tomcat]
  
  # 2. 开启“机会主义”模式：没认出指纹我也要跑！
  requires-mode: opportunistic

rules:
  r0:
    request:
      method: GET
      path:
        - "/examples/"
    expression:
      response.status == 200 && response.body.bcontains(b"Apache Tomcat")
```

---

## 6. 总结

- **Strict (默认)**：**精准打击**。没指纹就不跑。适合弱口令爆破、耗时长的脚本。
- **Opportunistic (进阶)**：**查缺补漏**。没指纹也跑，只有明确不是时才跳过。适合容易漏识别的组件、轻量级脚本。

学会了这一招，你的扫描器就能在**效率**和**覆盖率**之间自由切换了！

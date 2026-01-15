你好！欢迎来到 Afrog 指纹编写的世界。

这篇教程是专门为“新手”准备的。如果你不懂代码，不懂复杂的正则，也没关系。只要跟着做，你也能写出精准的指纹规则！

---

## 1. 为什么要写指纹 PoC？

想象一下，你手里有 1000 个网站 IP。
- **不写指纹**：你需要对这 1000 个 IP 挨个尝试弱口令、尝试 SQL 注入……效率极低，还容易被封。
- **写指纹**：Afrog 先看一眼（指纹识别），发现其中只有 5 个是“Nacos”系统。
- **结果**：你只需要对这 5 个系统跑“Nacos 弱口令”脚本。

**指纹 PoC 就是 Afrog 的“眼睛”，告诉 Afrog 面前的目标到底是什么。**

---

## 2. 准备工作

你只需要两个东西：
1. **Chrome 浏览器**（或者 Edge、Firefox）。
2. **一个测试目标**（你知道它是啥的网站，比如你自己搭建的 Nacos、Jenkins 或者 Tomcat）。

---

## 3. 实战演练：三步写出一个指纹

我们以一个常见的系统 **Nacos** 为例。

### 第一步：找特征（找不同）

打开 Nacos 的登录页面，右键点击空白处，选择“**查看网页源代码**”（View Page Source）。

我们要找一个**“只有 Nacos 有，别的网站几乎没有”**的字符串。

比如，我在源代码里看到了这行：
```html
<title>Nacos</title>
```
或者：
```html
<script src="js/main.js"></script>
```
显然后者太普通了，很多网站都有 `main.js`。但 `<title>Nacos</title>` 非常独特！

**选定特征：** `<title>Nacos</title>`

### 第二步：套模板（填空题）

下面是一个标准的指纹 PoC 模板，你只需要改我**加粗**的地方。

```yaml
id: nacos-fingerprint  # 1. 给它起个名，英文，小写，用横杠连起来

info:
  name: Nacos Fingerprint # 2. 名字，随便写
  author: yourname        # 3. 你的名字
  severity: info          # 指纹通常是 info 级别
  tags: fingerprint,nacos # 4. 关键！一定要有 fingerprint，后面跟上产品名

rules:
  r0:
    request:
      method: GET
      path:
        - "/"             # 5. 访问根目录
    expression:
      response.body.bcontains(b"<title>Nacos</title>") # 6. 把你找到的特征填在这
```

### 第三步：理解关键点

1. **`id`**: 必须唯一。
2. **`tags`**: 
   - **必须包含 `fingerprint`**：这告诉 Afrog “我是用来做指纹识别的”。
   - **必须包含 `nacos`**（产品名）：这是给后面弱口令脚本用的（**这就是 `requires` 门控的关键！**）。
3. **`expression`**: 
   - `response.body.bcontains(b"...")`: 意思是“响应体里包含...”。
   - 还可以用 `response.raw_header.bcontains(b"...")` 查响应头。

---

## 4. 进阶：如何让指纹更精准？

有时候一个特征怕误报，我们可以用逻辑组合。

比如，既要有 `<title>Nacos</title>`，**或者** 响应体里有 `console-ui`。

```yaml
rules:
  r0:
    request:
      method: GET
      path:
        - "/"
    expression:
      response.body.bcontains(b"<title>Nacos</title>") || response.body.bcontains(b"console-ui")
```

- `||` 表示 **或**（满足一个就行）。
- `&&` 表示 **且**（必须同时满足）。

---

## 5. 为什么要加 `tags: fingerprint, nacos`？

还记得我们提到的 **Requires 门控** 吗？

当你写好了这个指纹 PoC，以后别人写“Nacos 弱口令检测”脚本时，就可以加上一句：

```yaml
info:
  requires: [nacos]
```

**神奇的事情发生了：**
Afrog 会先跑你的指纹 PoC。
- 如果**命中**了（发现了 Nacos），Afrog 才会去跑那个弱口令脚本。
- 如果**没命中**，Afrog 直接跳过弱口令脚本，省时省力！

这就是**指纹 PoC** 在整个自动化扫描链路中的核心地位。

---

## 6. 总结

写指纹 PoC 就三步：
1. **F12 看源码**。
2. **找独一无二的字符串**。
3. **套用 YAML 模板**，记得打上 `fingerprint` 和 `产品名` 的 tag。

快去试试吧！把你的第一个指纹 PoC 保存为 `nacos-detect.yaml`，放到 Afrog 的 pocs 目录下，然后运行：

```bash
./afrog -t http://your-nacos-ip -P ./pocs/nacos-detect.yaml
```

看到绿色的 `[INFO]` 也就是成功啦！

继续阅读：[Afrog 指纹 PoC 进阶教程：巧用“机会主义”模式 (Opportunistic)](https://github.com/zan8in/afrog/wiki/Afrog-指纹-PoC-进阶教程：巧用“机会主义”模式-(Opportunistic))
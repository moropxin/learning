# W6 D1 · HTTP 协议与第一个 Servlet

> 2026-12-02（三）｜3 小时｜档位 C（看课 90 + 敲代码 60 + 算法 25 + 记录 5）
> 今天的目标只有一个：**在浏览器里看到你自己写的 Java 类返回的中文网页。**
> 看到那一刻，你就从"会 Java 语法"跨到了"会写后端"。

---

## 0. 今天会遇到的 9 个名词

先把词摆出来，看到不慌。后面的正文会一个个落地。

| 名词 | 一句话 | 类比 |
| --- | --- | --- |
| HTTP | 浏览器和服务器说话的**格式约定** | 寄快递的地址+面单规范 |
| 请求行 | 请求的第一行：`GET /hello HTTP/1.1` | 快递单上的"收件人+物品类别" |
| 请求头 | 键值对，告诉服务器"我是谁、我要什么格式" | 面单上的"寄件人、保价、到付" |
| 请求体 | POST 才有的正文 | 包裹里的东西 |
| URL / URI | 定位资源的一串字符 | 收件地址 |
| 端口 | 一台机器上区分不同服务的编号（Tomcat 默认 8080） | 同一栋楼的不同门牌 |
| Servlet | 运行在服务器上、处理 HTTP 请求的 **Java 类** | 前台接待员 |
| 容器（Tomcat） | 负责创建 Servlet、把请求交给它的**运行环境** | 公司本身（接待员属于公司） |
| war | Java Web 的打包格式（一个 zip） | 把整个店面打包成一个箱子送过去 |

---

## 1. 3 小时怎么分

| 时间块 | 分钟 | 做什么 | 别做什么 |
| --- | --- | --- | --- |
| 看课 | 90 | 黑马 JavaWeb：HTTP 协议、Tomcat、第一个 Servlet（1.25 倍速） | 别看 JSP 章节 |
| 敲代码 | 60 | 建工程 → 写 `/hello` → 打包 → 部署 → 浏览器访问成功 | 别一上来就配 IDEA 的 Tomcat，命令行更稳 |
| 算法 | 25 | 力扣 1 题（建议：20. 有效的括号） | 别贪多 |
| 记录 | 5 | 日志 + commit（术语 3 个记到术语表） | 别攒到周末 |

> ⚠️ 今天是整个计划里**最容易卡环境**的一天。如果 90 分钟内环境没跑通，**先跳过看课，直接用第 5 节的步骤走一遍**——环境跑通比看完视频重要。

---

## 2. HTTP 到底长什么样

### 2.1 一次请求，本质就是一段文本

你在浏览器输入 `http://localhost:8080/web-demo/hello`，浏览器实际发给服务器的东西长这样（**这就是全部，没有魔法**）：

```http
GET /web-demo/hello HTTP/1.1
Host: localhost:8080
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: text/html,application/xhtml+xml
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

拆开看只有三块：

```text
[请求行]  GET  /web-demo/hello  HTTP/1.1
          ↑方法  ↑路径             ↑协议版本

[请求头]  Host: localhost:8080
          User-Agent: ...
          （一行一个键值对，空行结束）

[请求体]  （GET 没有 body；POST 才有，表单/JSON 都在这里）
```

服务器回给你的是：

```http
HTTP/1.1 200 OK
Content-Type: text/html;charset=UTF-8
Content-Length: 62

<h1>你好，Servlet！</h1>
```

```text
[状态行]  HTTP/1.1  200  OK
                   ↑状态码

[响应头]  Content-Type: text/html;charset=UTF-8   ← 告诉浏览器"我是网页，用 UTF-8 解"
          Content-Length: 62                       ← 正文多少字节

[响应体]  <h1>你好，Servlet！</h1>                 ← 浏览器真正显示的东西
```

### 2.2 GET 和 POST 的区别（面试常问，先记结论）

| 对比项 | GET | POST |
| --- | --- | --- |
| 参数放哪 | URL 后面 `?name=tom&age=18` | 请求体里 |
| 长度限制 | 浏览器/服务器有 URL 长度限制 | 理论上无限制 |
| 安全性 | 参数在地址栏、日志、历史记录里都能看到 | 不显示在地址栏（**但不加密，抓包一样看得到**） |
| 幂等 | 幂等（查多少次结果一样） | 不幂等（提交两次就两单） |
| 典型用途 | 查询 | 新增/修改/登录 |

> **"POST 比 GET 安全"是错的**，POST 只是不显示在地址栏。要安全必须 HTTPS。

### 2.3 必须记住的状态码

| 状态码 | 含义 | 你什么时候会遇到 |
| --- | --- | --- |
| 200 | 成功 | 正常返回 |
| 302 | 重定向（`Location` 头指向新地址） | 登录成功后跳首页 |
| 304 | 资源没变，用缓存 | 刷新页面 |
| 400 | 请求参数有问题 | 参数类型不对 |
| 401 / 403 | 未认证 / 无权限 | 没登录、没权限 |
| 404 | 路径不存在 | **URL 写错、`@WebServlet` 路径和访问路径不匹配（新手最高频）** |
| 405 | 方法不允许 | 你只写了 `doPost`，却用浏览器地址栏访问（那是 GET） |
| 500 | 服务器内部异常 | 你的 Java 代码抛异常了 |

> 记住一条排查顺序：**404 找路径，405 找方法，500 看 Tomcat 控制台堆栈。**

### 2.4 动手 5 分钟：用 F12 看真实请求

1. 打开 Chrome，按 `F12` → 切到 `Network` 面板。
2. 访问任意网站（比如 `https://www.baidu.com`）。
3. 点第一条请求，看右侧 `Headers`：`Request Method`、`Status Code`、`Request Headers`。
4. 这就是你以后调接口时天天要看的东西。

---

## 3. Tomcat 是什么，为什么需要它

你写的 `HelloServlet` 只是一个普通 Java 类。**谁去 `new` 它？谁去调它的 `doGet`？谁把 HTTP 那串文本解析成 `HttpServletRequest`？**

答案是 Tomcat —— 它叫 **Servlet 容器**：

```mermaid
flowchart LR
    B["浏览器"] -->|"HTTP 文本"| T["Tomcat<br/>容器"]
    T -->|"解析成对象"| S["你的<br/>Servlet"]
    S -->|"写响应"| T
    T -->|"HTTP 文本"| B
```

它替你做了四件事：

1. 监听端口（默认 8080），接收 TCP 连接。
2. 把 HTTP 文本解析成 `HttpServletRequest` / `HttpServletResponse` 对象。
3. **创建你的 Servlet 实例并调用 `doGet`/`doPost`**（所以你的类里不用写 `main`）。
4. 管理生命周期：启动时 `init`、每次请求 `service`、关闭时 `destroy`。

### Servlet 的生命周期（今天就要背下来）

```mermaid
stateDiagram-v2
    [*] --> 创建: 第一次请求（或 load-on-startup）
    创建 --> init: 调用 init() 一次
    init --> service: 每次请求
    service --> service: doGet / doPost
    service --> destroy: Tomcat 正常关闭
    destroy --> [*]
```

| 阶段 | 方法 | 执行次数 |
| --- | --- | --- |
| 创建实例 | 构造方法 | **1 次** |
| 初始化 | `init()` | **1 次** |
| 处理请求 | `service()` → `doGet()`/`doPost()` | **每次请求** |
| 销毁 | `destroy()` | **1 次**（Tomcat 正常关闭时） |

> **重要认知：一个 Servlet 在容器里只有一个实例，但会被多个线程同时调用**——所以 Servlet 里**不要写成员变量存请求数据**（那是线程安全问题，和你在 W5 学的完全一样）。要存请求内的数据用 `request.setAttribute`。

---

## 4. 环境准备（15 分钟内搞定）

| 需要 | 版本建议 | 检查命令 |
| --- | --- | --- |
| JDK | 17（你已有） | `java -version` |
| Maven | 3.9+ | `mvn -v` |
| Tomcat | **10.1.x**（配套 `jakarta.*`） | 解压到 `D:\dev\tomcat10` 即可 |

> 🔴 **最容易踩的坑：`javax` 还是 `jakarta`**
> - Tomcat 9 及以前 → 包名是 `javax.servlet.*`
> - **Tomcat 10/11 → 包名是 `jakarta.servlet.*`**（Oracle 把 JavaEE 捐给 Eclipse 后改了名）
>
> 两者**不能混用**。黑马新版课程用的是 Tomcat 10，跟着用 `jakarta`；如果你看的是老视频（`javax`），就把 Tomcat 换成 9，别硬改包名。本文全程用 **Tomcat 10 + `jakarta`**。

目录结构（解压后就有）：

```text
D:\dev\tomcat10\
├── bin\        startup.bat / shutdown.bat  ← 启动、关闭
├── conf\       server.xml（改端口在这里）
├── logs\       日志（500 错误看这里）
└── webapps\    ★ 你的 war 包扔这里就会被自动部署
```

---

## 5. 第一个 Servlet：从建工程到浏览器看到中文

### 5.1 工程结构（照着建，一个文件都别少）

```text
web-demo\
├── pom.xml
└── src\
    └── main\
        ├── java\
        │   └── com\
        │       └── itheima\
        │           └── web\
        │               └── HelloServlet.java
        └── webapp\
            └── WEB-INF\
                └── web.xml        ← 可以没有内容，但要存在（工程骨架）
```

### 5.2 `pom.xml`（整份复制）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.itheima</groupId>
  <artifactId>web-demo</artifactId>
  <version>1.0-SNAPSHOT</version>
  <!-- war：打成 war 包给 Tomcat 部署；jar 是普通 Java 程序 -->
  <packaging>war</packaging>

  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <!-- servlet-api：编译时需要，运行时由 Tomcat 提供，所以 scope=provided -->
    <dependency>
      <groupId>jakarta.servlet</groupId>
      <artifactId>jakarta.servlet-api</artifactId>
      <version>6.0.0</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>

  <build>
    <!-- 打出来的包名：web-demo.war → 访问路径以 /web-demo 开头 -->
    <finalName>web-demo</finalName>
  </build>
</project>
```

> `scope=provided` 的含义：**编译要用，但打包时不带**。因为 Tomcat 自己已经有一份 `servlet-api` 了，你带一份进去会冲突（典型报错：`ClassCastException` 或启动时报 `jakarta.servlet.Servlet` 找不到）。

### 5.3 `HelloServlet.java`（整份复制，注释都在里面）

```java
// 文件：src/main/java/com/itheima/web/HelloServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.Date;

/**
 * 第一个 Servlet。
 * 1. 继承 HttpServlet —— 由容器回调，不需要写 main 方法
 * 2. @WebServlet("/hello") —— 相当于告诉 Tomcat：路径 /hello 由我处理
 */
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    // 生命周期①：初始化，Tomcat 启动后第一次访问时执行，只执行一次
    @Override
    public void init() {
        System.out.println("[HelloServlet] init() 执行，只执行一次");
    }

    // 生命周期②：处理 GET 请求（浏览器地址栏访问就是 GET）
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {

        System.out.println("[HelloServlet] doGet() 执行，每次请求都执行");

        // 告诉浏览器：返回的是 HTML，并且用 UTF-8 解码
        // 不写这一行 → 中文会变成乱码（这是今天第二个高频坑）
        resp.setContentType("text/html;charset=UTF-8");

        // 拿输出流：字符流，专门写文本（对应你在 W4 学的 Writer）
        PrintWriter out = resp.getWriter();

        out.write("<h1>你好，Servlet！</h1>");
        out.write("<p>服务器当前时间：" + new Date() + "</p>");
        // req 里就是浏览器发来的那串 HTTP 文本，被 Tomcat 解析成了对象
        out.write("<p>你用的请求方法：" + req.getMethod() + "</p>");
        out.write("<p>你的 IP：" + req.getRemoteAddr() + "</p>");
        // 不 flush 也可能自动刷，但显式 flush 更稳
        out.flush();
    }

    // 生命周期②的另一种：处理 POST 请求（表单提交）
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        // 这里简单复用 doGet，观察"同一个路径 GET 和 POST 都能进"
        doGet(req, resp);
    }

    // 生命周期③：销毁，Tomcat 正常关闭时执行（不写也行）
    @Override
    public void destroy() {
        System.out.println("[HelloServlet] destroy() 执行，Tomcat 关闭时执行");
    }
}
```

### 5.4 `web.xml`（可以整份复制，空的也行）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                             https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">
</web-app>
```

### 5.5 打包 + 部署 + 访问（三条命令，照着做）

在 `web-demo` 目录下执行：

```bash
# ① 打包（第一次会下载依赖，慢是正常的）
mvn clean package

# ② 把 war 拷到 Tomcat 的 webapps 目录（Windows 命令行；路径改成你自己的）
copy target\web-demo.war D:\dev\tomcat10\webapps\

# ③ 启动 Tomcat（双击 bin\startup.bat 也行）
D:\dev\tomcat10\bin\startup.bat
```

浏览器访问：

```text
http://localhost:8080/web-demo/hello
```

**这段 URL 是怎么拼出来的（新手最常错的地方）：**

| 片段 | 从哪来 |
| --- | --- |
| `http://localhost:8080` | Tomcat 监听的本机 8080 端口 |
| `/web-demo` | **war 包名**（`<finalName>web-demo</finalName>`） |
| `/hello` | **`@WebServlet("/hello")` 里的路径** |

> 少一段就是 404：
> - 少 `/web-demo` → 404
> - `@WebServlet` 写成 `/hello` 但访问 `/Hello` → 404（**大小写敏感**）

### 5.6 你应该看到什么

页面上：

```text
你好，Servlet！

服务器当前时间：Tue Dec 02 20:15:31 CST 2026
你用的请求方法：GET
你的 IP：0:0:0:0:0:0:0:1
```

Tomcat 控制台（`bin\startup.bat` 那个黑窗口）：

```text
[HelloServlet] init() 执行，只执行一次
[HelloServlet] doGet() 执行，每次请求都执行
12-Dec-2026 20:15:31.123 信息 [http-nio-8080-exec-1] ...
```

**刷新页面 3 次**，观察：`init()` 只打印 1 次，`doGet()` 打印 4 次 —— 这就是生命周期。

---

## 6. 中文乱码：今天一定会遇到

### 6.1 两个方向，两个原因

```mermaid
flowchart TB
    subgraph 响应
      A["Java 里的字符串<br/>（UTF-16）"] -->|"setContentType<br/>charset=UTF-8"| B["字节流<br/>发给浏览器"]
      B -->|"浏览器按响应头解码"| C["页面显示"]
    end
    subgraph 请求
      D["浏览器提交<br/>表单数据"] -->|"按页面编码发送"| E["Tomcat 解码"]
      E -->|"req.setCharacterEncoding"| F["Java 字符串"]
    end
```

| 方向 | 症状 | 解决办法 |
| --- | --- | --- |
| 响应（Java → 浏览器） | 页面显示 `ä½ å¥½` 或 `???` | **`resp.setContentType("text/html;charset=UTF-8");` 且必须在 `getWriter()` 之前** |
| 请求（浏览器 → Java） | `req.getParameter("name")` 拿到乱码 | **`req.setCharacterEncoding("UTF-8");` 且必须在 `getParameter` 之前** |

> Tomcat 8 以后 GET 默认就是 UTF-8，POST 默认也是 UTF-8，但**显式写一行永远没错**，而且面试问"怎么解决乱码"你要能说出这两行。

### 6.2 验证实验（5 分钟）

1. 把 `resp.setContentType(...)` 那一行**注释掉**，重启 Tomcat（改了 Java 代码必须重新打包+重启）。
2. 刷新页面 → 中文变成 `??` 或方块。
3. 恢复那一行 → 正常。

这个实验一定要亲手做一次，**"知道"和"见过"是两回事**。

---

## 7. 注解 vs web.xml：为什么现在不用配 XML

| 方式 | 写法 | 特点 |
| --- | --- | --- |
| 注解（推荐） | `@WebServlet("/hello")` | 一个类自带映射，改起来直观 |
| XML | `<servlet><servlet-name>..</servlet-name><url-pattern>/hello</url-pattern></servlet>` | 老项目常见，改配置不用重编译 |

> Spring 时代两者都少了（用 `@RestController` 注解），但 **Servlet 注解的思路（扫描 + 反射 + 注册）就是 Spring 的雏形**，明天讲 Spring 时你会回来感谢今天的。

---

## 8. 动手任务 A–D（60 分钟，按顺序做）

| 任务 | 做什么 | 验收标准 |
| --- | --- | --- |
| A | 把上面的 `/hello` 完整跑通 | 浏览器看到"你好，Servlet！"+ 当前时间 |
| B | 刷新 3 次，观察控制台 | 能说出 `init` 1 次、`doGet` 4 次的原因 |
| C | 新建 `/time` Servlet，返回当前时间（只返回纯文本 `text/plain`） | 访问 `/web-demo/time` 看到时间，无 HTML 标签 |
| D | 故意制造 3 个错误并记录现象：①访问 `/hello` 去掉 `/web-demo`；②`@WebServlet("/hello")` 改成 `/Hello` 后访问小写；③删掉 `extends HttpServlet` | 分别得到什么状态码？填下表 |

**任务 D 记录表（必须填）：**

| 错误 | 现象（状态码/报错） | 原因一句话 |
| --- | --- | --- |
| 去掉 `/web-demo` | | |
| 大小写不一致 | | |
| 不继承 `HttpServlet` | | |

---

## 9. 练习（做完再看答案）

### 判断（5 题，每题 1 分）

**1.** Servlet 类需要写 `main` 方法才能运行。（ ）

> 答：错

**2.** 一个 Servlet 在 Tomcat 里只有一个实例，但可能被多个线程同时调用。（ ）

> 答：对

**3.** `resp.setContentType("text/html;charset=UTF-8")` 写在 `getWriter()` 之后也没问题。（ ）

> 答：错，getwriter之后编码形式就确定下来了

**4.** Tomcat 10 里 `HttpServlet` 的包名是 `javax.servlet.http`。（ ）

> 答：错，tomcat10+才是`javax.servlet.http`，往前的版本是javax

**5.** GET 请求的参数放在请求体里。（ ）

> 答：错，get请求在url字符串里，post才是放在请求体

### 选择（5 题，每题 1 分）

**6.** 访问 `http://localhost:8080/web-demo/hello` 返回 404，最不可能的原因是：
A. `@WebServlet` 路径写成了 `/hello1`
B. war 包名不是 `web-demo`
C. Tomcat 没启动
D. `doGet` 方法里没有 `out.flush()`

> 答：D

**7.** Servlet 的 `init()` 方法执行次数是：
A. 每次请求一次　B. 整个应用生命周期内一次　C. 两次　D. 从不执行

> 答：B

**8.** 关于 `scope=provided`，正确的是：
A. 编译和运行都需要，且打包进 war
B. 编译需要，运行时由 Tomcat 提供，不打包
C. 只在运行时需要
D. 完全不需要这个依赖

> 答：B

**9.** 只写了 `doPost`，用浏览器地址栏访问该路径，会得到：
A. 200　B. 404　C. 405　D. 500

> 答：C

**10.** 下列哪个是"响应"阶段中文乱码的直接原因：
A. 请求没有设 `setCharacterEncoding`
B. 响应没有设 `Content-Type` 的 charset
C. JDK 版本太低
D. 没有写 `out.flush()`

> 答：B

### 简答（3 题，每题 2 分）

**11.** 用自己的话说清"Tomcat 帮你做了什么"（至少 3 件事）。

> 答：监听端口，接受TCP链接。把http文本解析为 `HttpServletRequest`/`HttpServletResponse` 对象。管理生命周期（init，destroy）

**12.** 为什么 Servlet 里不建议用成员变量保存请求数据？

> 答：因为单一变量多次访问，多个请求同时发生会引发并发问题

**13.** 一次 HTTP 请求由哪三部分组成？响应呢？

> 答：请求：请求行（方法+路径+协议）+请求头（键对值）+请求体（get有，post无）
      响应：状态行（版本+状态码+原因）+响应头+响应体
<details><summary><b>参考答案</b></summary>

**判断**
1. ✗ —— Servlet 由容器回调，没有 `main`，`doGet` 由 Tomcat 调用。
2. ✓ —— 单实例多线程，所以成员变量会有线程安全问题；请求内数据用 `request.setAttribute`。
3. ✗ —— 必须在 `getWriter()` **之前**。`getWriter()` 一旦被调用，响应头就定下来了，之后再设 charset 无效（甚至抛异常）。
4. ✗ —— Tomcat 10+ 是 `jakarta.servlet.http`；`javax` 是 Tomcat 9 及以前。
5. ✗ —— GET 的参数在 URL 查询串里（`?a=1`），POST 才在请求体。

**选择**
6. **D** —— 不 flush 顶多内容晚一点到，不会 404。404 只跟"路径/包名/服务是否启动"有关。
7. **B** —— `init` 在第一次请求时执行一次（配 `load-on-startup` 则启动时执行）；`service/doGet` 才是每次请求。
8. **B** —— provided = 编译要用、运行由容器给、不打进包。
9. **C** —— `HttpServlet.service()` 发现没有 `doPost` 对应… 准确说：只重写 `doPost` 没重写 `doGet`，父类 `doGet` 会返回 `405 Method Not Allowed`（HTTP/1.1 规定）。而浏览器地址栏是 GET → 405。
10. **B** —— 响应乱码是"浏览器不知道用什么编码解"，由 `Content-Type` 的 charset 决定。

**简答**
11. ①监听端口、接收 TCP 连接；②把 HTTP 文本解析成 `HttpServletRequest`/`HttpServletResponse` 对象；③创建并管理 Servlet 实例、按请求方法调用 `doGet`/`doPost`；④管理生命周期（`init` 一次、`destroy` 一次）；⑤把响应对象写回成 HTTP 文本发给浏览器。
12. 因为一个 Servlet **只有一个实例**，多个请求由多个线程同时进入。成员变量是实例级共享的，A 用户的请求可能把值写进 B 用户的响应里（数据错乱），甚至引发并发问题。请求内的数据放 `request` 域（`setAttribute`），整个应用共享的才放 `application` 域。
13. 请求 = 请求行（方法 + 路径 + 协议版本）+ 请求头（键值对）+ 请求体（GET 无 / POST 有）；响应 = 状态行（版本 + 状态码 + 原因短语）+ 响应头 + 响应体。

</details>

---

## 10. 高频坑（今天八成会踩）

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 404 | war 包名 ≠ URL 里的项目名；`@WebServlet` 路径不符；Tomcat 没启动 | 三个片段逐一核对（5.5 节的表） |
| 405 | 只写了 `doPost`，用浏览器（GET）访问 | 补 `doGet`，或用 Postman 发 POST |
| 500 + 堆栈里 `ClassNotFoundException: jakarta.servlet...` | 用了 Tomcat 9（`javax`）却写 `jakarta`，或反过来 | 版本对齐：Tomcat 10 ↔ `jakarta`；Tomcat 9 ↔ `javax` |
| 中文变 `??` | 没设 `setContentType` 或设置在 `getWriter()` 之后 | 第一行就设 |
| 改了代码刷新没变化 | 没重新 `mvn package` + 没覆盖 war + 没重启 | 三件事都做（或配置 IDEA 热部署） |
| 端口被占用 `Port 8080 required by Tomcat` | 上次的 Tomcat 没关干净 / 别的软件占了 8080 | 关掉旧进程，或改 `conf/server.xml` 的 `Connector port` |
| `webapps` 里放了 war 但没部署 | Tomcat 启动时才会解压 war；启动后再放需要等自动部署或重启 | 先放 war 再启动 |

---

## 11. 30 秒回顾卡

```text
HTTP 请求 = 请求行 + 请求头 + 请求体
HTTP 响应 = 状态行 + 响应头 + 响应体
Tomcat = Servlet 容器：解析 HTTP、创建 Servlet、调 doGet/doPost、管生命周期
生命周期：构造(1) → init(1) → service(每次) → destroy(1)
一个 Servlet 只有一个实例 → 成员变量不安全 → 请求数据放 request 域
URL = 端口 + war 名 + @WebServlet 路径
404 找路径 / 405 找方法 / 500 看控制台
```

---

## 12. 今天要记的 3 个术语（追加到术语表）

| 术语 | 一句话 | 我今天在哪里遇到 |
| --- | --- | --- |
| Servlet | 运行在服务器、由容器调用来处理 HTTP 请求的 Java 类 | `/hello` 那个类 |
| 容器 / Tomcat | 负责解析 HTTP、实例化并调用 Servlet 的运行环境 | 黑窗口里的启动日志 |
| 生命周期 | `init` 一次、`service` 每次、`destroy` 一次 | 刷新 3 次看控制台 |

---

## 13. 面试一句话

> "Servlet 是 JavaEE 规范里定义的服务端组件，本质是一个由容器管理的 Java 类：容器负责解析 HTTP 请求、创建并复用单个 Servlet 实例、按请求方法调用 `doGet`/`doPost`，开发者只需要实现业务逻辑。因为单实例多线程，Servlet 里不能用成员变量保存请求数据。"

---

## 14. 明天预告（12/03，W6 D2）

Servlet 的**请求与响应细节**：`getParameter` 拿参数（含中文乱码处理）、`getParameterValues`、请求转发与重定向的 3 点区别、四大作用域，以及**用 Jackson 返回 JSON**——从明天开始，你写的东西就不只是网页，而是**接口**了。

> 今晚收工前，把 `/hello` 跑通的那张截图留着，12/13 做简历时"项目截图"栏就用得上这类证据。

# W6 D2 · 请求参数、JSON、转发重定向、会话（轻量版）

> 2026-12-12（六）｜3 小时｜**黑马课程深度即可**，不加深
> 今天把 JavaWeb 剩下的四件事一次做完：拿参数 → 返回 JSON → 转发/重定向 → 登录态。
> 做完这四个，W6 就只剩 Filter 一天，然后直接进 SpringBoot。

---

## 0. 四个名词（30 秒）

| 名词 | 一句话 |
| --- | --- |
| `getParameter` | 从请求里按名字取值（GET 从 URL、POST 从请求体，都走它） |
| JSON | 前后端传数据的文本格式：`{"code":1,"msg":"ok","data":{...}}` |
| 转发 / 重定向 | 服务器内部转（地址栏不变） / 让浏览器重新请求（地址栏变） |
| Session | 服务器端存"这个用户是谁"的地方，靠一个 `JSESSIONID` Cookie 认人 |

---

## 1. 时间分配

| 块 | 分钟 | 做什么 |
| --- | --- | --- |
| 看课 | 90 | 黑马：Request/Response、转发重定向、Cookie/Session、JSON（1.25–1.5 倍速） |
| 敲代码 | 60 | 下面 4 个 Demo 按顺序跑通 |
| 算法 | 25 | 力扣 1 题 |
| 记录 | 5 | 日志 + commit |

---

## 2. 拿参数（10 分钟，看代码就够）

```java
// 文件：src/main/java/com/itheima/web/ParamServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Arrays;

@WebServlet("/param")
public class ParamServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        // POST 中文必须先设编码，且必须在 getParameter 之前
        req.setCharacterEncoding("UTF-8");
        resp.setContentType("text/plain;charset=UTF-8");

        String name = req.getParameter("name");            // 取不到返回 null
        String age  = req.getParameter("age");             // 永远是 String，要自己转
        String[] hobby = req.getParameterValues("hobby");   // 同名多值用 Values

        resp.getWriter().write(
            "name=" + name + ", age=" + (age == null ? "null" : Integer.parseInt(age))
            + ", hobby=" + Arrays.toString(hobby));
    }
}
```

测试地址（浏览器直接访问即可，GET）：

```text
http://localhost:8080/web-demo/param?name=张三&age=18&hobby=java&hobby=mysql
```

**输出：**

```text
name=张三, age=18, hobby=[java, mysql]
```

> 三个必记点：① 取不到返回 `null`，别直接 `.length()`；② 永远是 String，整数要 `Integer.parseInt`；③ POST 中文先 `setCharacterEncoding("UTF-8")`。

---

## 3. 返回 JSON（15 分钟，今天最重要）

接口时代没人返回 HTML，都是 JSON。手工拼字符串容易错，用 **Jackson**。

### 3.1 加依赖（`pom.xml` 的 `<dependencies>` 里追加）

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.17.2</version>
</dependency>
```

### 3.2 统一返回体 + 一个返回 JSON 的 Servlet

```java
// 文件：src/main/java/com/itheima/web/JsonServlet.java
package com.itheima.web;

import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

@WebServlet("/json")
public class JsonServlet extends HttpServlet {

    // ObjectMapper 是线程安全的，做成静态成员没问题（它不是"请求数据"）
    private static final ObjectMapper MAPPER = new ObjectMapper();

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        // 返回 JSON 用 application/json，不是 text/html
        resp.setContentType("application/json;charset=UTF-8");

        // 统一返回体：所有接口都长这样，前端好处理
        Map<String, Object> result = new HashMap<>();
        result.put("code", 1);
        result.put("msg", "ok");

        Map<String, Object> data = new HashMap<>();
        data.put("name", "张三");
        data.put("age", 18);
        result.put("data", data);

        // writeValueAsString 把对象转成 JSON 字符串（内部用反射读字段，呼应 W5 的反射）
        resp.getWriter().write(MAPPER.writeValueAsString(result));
    }
}
```

浏览器访问 `http://localhost:8080/web-demo/json`：

```json
{"msg":"ok","code":1,"data":{"name":"张三","age":18}}
```

> 字段顺序不固定是正常的（HashMap 无序）。要固定顺序用 `LinkedHashMap`。

---

## 4. 转发 vs 重定向（20 分钟，面试必问）

```java
// 文件：src/main/java/com/itheima/web/ForwardServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/forward")
public class ForwardServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        // 转发：服务器内部转给另一个 Servlet/JSP，浏览器不知道，地址栏不变
        // 可以带数据：request 域在整个转发链里共享
        req.setAttribute("from", "ForwardServlet");
        req.getRequestDispatcher("/target").forward(req, resp);
    }
}
```

```java
// 文件：src/main/java/com/itheima/web/RedirectServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/redirect")
public class RedirectServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        // 重定向：告诉浏览器"你去访问 /target"，浏览器会发起第二次请求
        // 状态码 302 + Location 头；地址栏会变；request 域数据丢失
        resp.sendRedirect("/web-demo/target");
    }
}
```

```java
// 文件：src/main/java/com/itheima/web/TargetServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/target")
public class TargetServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        resp.setContentType("text/plain;charset=UTF-8");
        Object from = req.getAttribute("from");   // 转发能拿到，重定向拿到 null
        resp.getWriter().write("到了 /target，from=" + from);
    }
}
```

访问 `/forward` → 地址栏仍是 `/forward`，页面显示 `from=ForwardServlet`。
访问 `/redirect` → 地址栏变成 `/target`，页面显示 `from=null`。

| 对比 | 转发 `forward` | 重定向 `sendRedirect` |
| --- | --- | --- |
| 请求次数 | **1 次** | **2 次** |
| 地址栏 | 不变 | 变 |
| request 域 | **能共享** | 丢失 |
| 能否跳外站 | 不能（只能站内） | 能（`http://baidu.com` 也行） |
| 用在哪 | 查完数据转页面 | 登录成功后跳首页、防止表单重复提交 |

> **一句话记法**：转发是**服务器内部转交**，重定向是**让浏览器再跑一趟**。

---

## 5. 四个作用域（5 分钟，表格记住就够）

| 作用域 | 对象 | 存活范围 | 典型用途 |
| --- | --- | --- | --- |
| page | 当前 JSP 页面 | 页面执行完就没 | JSP 时代用，现在基本不用 |
| request | `HttpServletRequest` | 一次请求（含转发链） | 转发时带数据 |
| session | `HttpSession` | 一次会话（默认 30 分钟不活动过期） | **登录用户信息** |
| application | `ServletContext` | 整个应用（Tomcat 重启才没） | 全局配置、在线人数 |

---

## 6. 登录态：Session 最小实现（25 分钟，今天的高潮）

```java
// 文件：src/main/java/com/itheima/web/LoginServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import java.io.IOException;

@WebServlet("/login")
public class LoginServlet extends HttpServlet {
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        req.setCharacterEncoding("UTF-8");
        resp.setContentType("text/plain;charset=UTF-8");

        String username = req.getParameter("username");
        String password = req.getParameter("password");

        // 这里先写死，W7 会换成查数据库
        if ("admin".equals(username) && "123456".equals(password)) {
            // getSession() 会创建会话，并通过响应头 Set-Cookie: JSESSIONID=xxx 发给浏览器
            HttpSession session = req.getSession();
            session.setAttribute("loginUser", username);
            resp.getWriter().write("登录成功，sessionId=" + session.getId());
        } else {
            resp.getWriter().write("用户名或密码错误");
        }
    }
}
```

```java
// 文件：src/main/java/com/itheima/web/MeServlet.java
package com.itheima.web;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import java.io.IOException;

@WebServlet("/me")
public class MeServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        resp.setContentType("text/plain;charset=UTF-8");

        // false：没有就别新建，否则每个游客都会拿到一个空 session
        HttpSession session = req.getSession(false);
        if (session == null || session.getAttribute("loginUser") == null) {
            resp.getWriter().write("未登录（401）");
            return;
        }
        resp.getWriter().write("当前登录用户：" + session.getAttribute("loginUser"));
    }
}
```

**验证步骤（照着做）：**

1. 先用浏览器直接访问 `/web-demo/me` → 显示"未登录"。因为浏览器地址栏是 GET，而登录是 POST。
2. 用 Postman 发 POST `http://localhost:8080/web-demo/login`，Body 选 `x-www-form-urlencoded`，填 `username=admin`、`password=123456` → 返回"登录成功，sessionId=..."。
3. **同一个 Postman 里**再发 GET `/web-demo/me` → 显示"当前登录用户：admin"（Postman 自动带上了 Cookie）。
4. 回到浏览器访问 `/web-demo/me` → 仍是"未登录"（浏览器没那个 Cookie，**这就是会话隔离**）。

> **原理一句话**：服务器在内存里存 `sessionId → {loginUser: admin}`，浏览器只存 `sessionId`（Cookie）。之后每次请求带上它，服务器就知道"你是谁"。

---

## 7. 动手任务（60 分钟）

| 任务 | 内容 | 验收 |
| --- | --- | --- |
| A | 跑通 `/param`，用 URL 传中文参数 | 页面正确显示中文，不乱码 |
| B | 跑通 `/json` + Postman 查看返回 | 返回 `application/json`，格式是 `{code,msg,data}` |
| C | 跑通 `/forward` 与 `/redirect`，对比地址栏和 `from` 值 | 能口头说出 3 点区别 |
| D | 跑通登录链路：Postman 登录 → 同一 Postman 访问 `/me` | 看到 `admin`；换浏览器访问看到"未登录" |

---

## 8. 练习（做完再看答案）

**判断（3 题）**

**1.** `getParameter` 取不到值时返回空字符串 `""`。（ ）

> 答：错

**2.** 重定向后 `request` 域里的数据还能拿到。（ ）

> 答：错

**3.** `getSession()` 和 `getSession(false)` 的区别是：前者没有就创建，后者没有返回 `null`。（ ）

> 答：对

**选择（3 题）**

**4.** 登录成功后跳首页，应使用：
A. `forward`　B. `sendRedirect`　C. `getRequestDispatcher`　D. `setAttribute`

> 答：B

**5.** 返回 JSON 时，`Content-Type` 应设为：
A. `text/html;charset=UTF-8`　B. `application/json;charset=UTF-8`　C. `text/plain`　D. 不用设

> 答：B

**6.** 下列哪个**不是** session 的特征：
A. 数据存在服务器　B. 靠 JSESSIONID 认人　C. 浏览器关闭就一定立即失效　D. 默认 30 分钟不活动过期

> 答：C

**简答（2 题）**

**7.** 说出转发与重定向的三个区别。

> 答：

**8.** 浏览器禁用 Cookie 后，Session 还能用吗？说明原因。

> 答：

<details><summary><b>参考答案</b></summary>

1. ✗ —— 返回 `null`，不是 `""`。所以要先判 null 再用。
2. ✗ —— 重定向是第二次请求，request 域是新的，数据丢失。
3. ✓ —— 说得对。
4. **B** —— 登录成功要让地址栏变、且能跳外站，用重定向；转发用于"服务器内部带数据转页面"。
5. **B** —— 前端靠 `Content-Type` 判断怎么解析。
6. **C** —— 浏览器关闭不代表服务端 session 立刻失效（服务端靠超时清理）；但 **Cookie 若是会话级**，关浏览器会丢 Cookie，下次就认不出——注意区分"Cookie 丢了"和"session 失效了"。
7. ①请求次数：转发 1 次、重定向 2 次；②地址栏：转发不变、重定向变；③数据共享：转发的 request 域能带数据，重定向不能；④转发只能站内，重定向可跳外站。
8. 能用，但会退化：Session 靠 `JSESSIONID` 这个 Cookie 识别，禁用 Cookie 后浏览器不带它，服务端每次都会认为是新会话。补救：URL 重写（`;jsessionid=xxx`）或改用 Token（JWT）——这正是 W7 之后 SpringBoot 项目里会做的事。

</details>

---

## 9. 高频坑

| 现象 | 原因 |
| --- | --- |
| `getParameter` 全是 null | 参数名拼错 / 表单字段名和代码不一致 / Content-Type 不是表单类型 |
| POST 中文乱码 | 没 `setCharacterEncoding("UTF-8")`，或写在 `getParameter` 之后 |
| 返回 JSON 但浏览器提示下载 | `Content-Type` 设成了 `application/octet-stream` 之类 |
| 转发后 404 | 转发路径写成 `/web-demo/target`（转发是**站内路径**，不带项目名，写 `/target`） |
| 重定向后 404 | 重定向路径**要带项目名**（`/web-demo/target`），因为它由浏览器发起 |
| 每个请求都"未登录" | 用了 `getSession()` 新建而不是 `getSession(false)`，或跨端口/跨域导致 Cookie 没带上 |

> 转发 vs 重定向的**路径写法相反**（一个不带项目名、一个要带），这是最容易混的一点，单独记。

---

## 10. 30 秒卡

```text
参数：getParameter（取不到 null）/ getParameterValues（多值）/ POST 先设 UTF-8
JSON：Jackson 的 ObjectMapper.writeValueAsString + Content-Type: application/json
转发 forward：1 次请求、地址栏不变、request 域共享、路径不带项目名
重定向 sendRedirect：2 次请求、地址栏变、数据丢失、路径带项目名
会话：session 存服务器、JSESSIONID 存浏览器、getSession(false) 判登录
```

---

## 11. 今天要记的 3 个术语

| 术语 | 一句话 |
| --- | --- |
| 会话（Session） | 服务器端保存的"你是谁"的状态，靠 Cookie 里的 `JSESSIONID` 关联 |
| 统一返回体 | 所有接口都返回 `{code,msg,data}`，前端只写一套解析逻辑 |
| 转发/重定向 | 服务器内部转交 / 让浏览器重新请求 |

---

## 12. 面试一句话

> "Servlet 里用 `getParameter` 取参数、`getSession` 存登录态。转发是服务器内部转交，一次请求、地址栏不变、request 域可共享；重定向是返回 302 让浏览器重新请求，两次请求、地址栏变化、数据丢失。前后端分离后接口统一返回 JSON，登录态也逐步从 Session 换成 JWT。"

---

## 13. 明天预告（12/13，W6 D3）

**Filter + 统一返回体收口**，然后 12/14 直接进 SpringBoot（Maven + 三层 + MyBatis）。

> 明天是 JavaWeb 的最后一天。今晚把 `/me` 那条链路跑通就行，不要求更多。

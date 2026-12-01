# W5 D6 · 反射速通 + M2 收官总测

> 2026-12-01（二）｜W5 第 6 天（收官）｜预计 3 小时 + 10 分钟休息

> 今天是"半天学、半天考"。
> 前 90 分钟：反射——**不钻原理，只要能看懂框架代码**。
> 后 90 分钟：60 题闭卷总测 → **M2 JavaSE 收官判定**。

## 0. 今天怎么分

| 时段 | 分钟 | 做什么 | 产出 |
| --- | --- | --- | --- |
| 反射 | 90 | 读 §2–§6 + 敲 3 个 Demo（60 看 + 30 敲） | 3 个 java 文件 |
| 休息 | 10 | 离开屏幕 | — |
| 总测 | 90 | 闭卷做 [`卷1-干净版试卷.md`](自检/卷1-干净版试卷.md) 60 题 | 一张答卷 |
| 订正 | 30 | 对答案 + 填错题表 + 算分 | 薄弱点清单 |
| 收尾 | 10 | 更新 `PROGRESS.md` + commit | M2 判定 |

> 今天是本周唯一一次"3 小时 + 30 分钟"的日子。多出来的半小时是订正，**订正比考试更重要**——考试只是找出洞在哪，订正才是补洞。

## 1. 反射：一句话说清它是干什么的

**正常写代码**：你知道类名，编译期就定死了。

```java
User u = new User();     // 编译时就知道是 User
u.setName("张三");        // 编译时就知道有 setName
```

**反射**：程序运行时才拿到类名（比如从配置文件的字符串里），动态创建对象、调用方法。

```java
String className = "com.demo.User";              // 配置里读出来的
Class<?> clazz = Class.forName(className);       // 运行时才知道是谁
Object obj = clazz.getDeclaredConstructor().newInstance();
clazz.getMethod("setName", String.class).invoke(obj, "张三");
```

**为什么框架离不开它**：Spring 要读你的 `@Service` 注解、MyBatis 要把数据库字段塞进你的实体类字段——它们**编译时根本不知道你写了什么类**，只能在运行时"照着你的类反射着办"。

一句话：**反射 = 让程序在运行时读写自己的结构（类、构造器、方法、字段、注解）。**

## 2. 拿 `Class` 对象的三种方式

```java
// 文件：ReflectBasicDemo.java
public class ReflectBasicDemo {

    public static void main(String[] args) throws Exception {
        // ① 类名.class —— 编译期已知，最快，最常用
        Class<?> c1 = String.class;

        // ② 对象.getClass() —— 已有对象时用
        Class<?> c2 = "hello".getClass();

        // ③ Class.forName("全限定名") —— 运行时按字符串加载，框架最爱用
        Class<?> c3 = Class.forName("java.lang.String");

        System.out.println("① " + c1.getName());
        System.out.println("② " + c2.getName());
        System.out.println("③ " + c3.getName());
        System.out.println("三种方式拿到的是同一个 Class 吗：" + (c1 == c2 && c2 == c3));
    }
}
// 输出：
// ① java.lang.String
// ② java.lang.String
// ③ java.lang.String
// 三种方式拿到的是同一个 Class 吗：true
```

**重要**：一个类在 JVM 里**只有一个 `Class` 对象**，三种方式拿到的是同一个（`==` 为 true）。这就是 Spring 能用 `Class` 做缓存 key 的原因。

## 3. 创建对象、调方法、改字段

```java
// 文件：ReflectOperateDemo.java
import java.lang.reflect.Constructor;
import java.lang.reflect.Field;
import java.lang.reflect.Method;

public class ReflectOperateDemo {

    static class User {
        private String name;
        private int age;

        public User() { }

        public User(String name, int age) {
            this.name = name;
            this.age = age;
        }

        public String sayHello(String prefix) {
            return prefix + "，我是 " + name + "，今年 " + age + " 岁";
        }

        private void secret() {
            System.out.println("（私有方法被反射调用了）");
        }
    }

    public static void main(String[] args) throws Exception {
        Class<?> clazz = User.class;

        // ---------- 1. 无参构造 ----------
        Object u1 = clazz.getDeclaredConstructor().newInstance();
        System.out.println("无参创建：" + u1.getClass().getSimpleName());

        // ---------- 2. 有参构造 ----------
        Constructor<?> ctor = clazz.getDeclaredConstructor(String.class, int.class);
        Object u2 = ctor.newInstance("张三", 20);
        System.out.println("有参创建完成");

        // ---------- 3. 调 public 方法 ----------
        Method hello = clazz.getMethod("sayHello", String.class);
        Object result = hello.invoke(u2, "你好");     // 相当于 u2.sayHello("你好")
        System.out.println("方法返回：" + result);

        // ---------- 4. 调 private 方法（必须 setAccessible） ----------
        Method secret = clazz.getDeclaredMethod("secret");
        secret.setAccessible(true);                   // 打开私有访问
        secret.invoke(u2);

        // ---------- 5. 改 private 字段 ----------
        Field ageField = clazz.getDeclaredField("age");
        ageField.setAccessible(true);
        System.out.println("改之前 age=" + ageField.get(u2));
        ageField.set(u2, 99);
        System.out.println("改之后 age=" + ageField.get(u2));

        // ---------- 6. 再调一次方法，验证字段真的变了 ----------
        System.out.println(hello.invoke(u2, "改完"));
    }
}
// 输出：
// 无参创建：User
// 有参创建完成
// 方法返回：你好，我是 张三，今年 20 岁
// （私有方法被反射调用了）
// 改之前 age=20
// 改之后 age=99
// 改完，我是 张三，今年 99 岁
```

### 必须分清的两组方法

| 方法 | 拿到什么 | 包含私有吗 |
| --- | --- | --- |
| `getMethod` / `getMethods` | 本类 **public** + 继承来的 public | ❌ |
| `getDeclaredMethod` / `getDeclaredMethods` | 本类**所有**（含 private） | ✅ |
| `getConstructor` / `getConstructors` | public 构造器 | ❌ |
| `getDeclaredConstructor` | 任意构造器（含 private） | ✅ |
| `getField` / `getDeclaredField` | 同上对应关系 | ❌ / ✅ |

**`getDeclaredXxx` 只是"拿得到"，访问私有还得 `setAccessible(true)`。**

> JDK 9+ 用 `clazz.getDeclaredConstructor().newInstance()`，不要用已废弃的 `clazz.newInstance()`。

## 4. 注解：定义 + 反射读取

```java
// 文件：AnnotationDemo.java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Method;

public class AnnotationDemo {

    // ---------- ① 定义一个注解 ----------
    @Retention(RetentionPolicy.RUNTIME)   // 保留到运行时，反射才能读到
    @Target(ElementType.METHOD)           // 只能标在方法上
    @interface MyTest {
        String value() default "";        // 注解的"属性"，写法像方法
    }

    // ---------- ② 用注解标记方法 ----------
    static class Calculator {

        @MyTest("加法")
        public void testAdd() {
            System.out.println("  执行 testAdd：1+1=" + (1 + 1));
        }

        @MyTest("减法")
        public void testSub() {
            System.out.println("  执行 testSub：1-1=" + (1 - 1));
        }

        public void notATest() {
            System.out.println("  这个方法不该被执行");
        }
    }

    // ---------- ③ 反射扫描并执行所有带 @MyTest 的方法 ----------
    public static void main(String[] args) throws Exception {
        Class<?> clazz = Calculator.class;
        Object instance = clazz.getDeclaredConstructor().newInstance();

        for (Method m : clazz.getDeclaredMethods()) {
            if (m.isAnnotationPresent(MyTest.class)) {         // 是否标了 @MyTest
                MyTest anno = m.getAnnotation(MyTest.class);
                System.out.println("发现测试方法：" + m.getName() + "（" + anno.value() + "）");
                m.invoke(instance);                            // 执行它
            }
        }
    }
}
// 输出：
// 发现测试方法：testSub（减法）
//   执行 testSub：1-1=0
// 发现测试方法：testAdd（加法）
//   执行 testAdd：1+1=2
```

**注解三个元注解，记这三个就够**：

| 元注解 | 作用 | 常用值 |
| --- | --- | --- |
| `@Retention` | 保留到哪个阶段 | `SOURCE` < `CLASS` < **`RUNTIME`**（反射要读必须 RUNTIME） |
| `@Target` | 能标在什么位置 | `TYPE`、`METHOD`、`FIELD`、`PARAMETER` |
| `@Documented` | 生成文档时带上 | — |

**`@Retention(RUNTIME)` 是死在面试里的一个点**：默认是 `CLASS`，反射读不到。所以自定义注解想被框架扫描，必须显式写 `RUNTIME`。

## 5. 反射的性能与边界（面试常问的"反射慢在哪"）

| 问题 | 说明 |
| --- | --- |
| 慢在哪 | 每次 `getMethod`/`invoke` 都要做访问检查、参数装箱、方法解析，比直接调用慢几十倍 |
| 现在还好吗 | JDK 有 `MethodHandle`、`invoke` 的 inflation 优化，实际框架里早已不是瓶颈 |
| 框架怎么处理 | 缓存 `Method`/`Constructor`（Spring 的 `BeanDefinition`、MyBatis 的 `ResultMap` 都缓存） |
| 破坏封装 | `setAccessible(true)` 能碰私有成员，模块化（JDK9+）下受 `--add-opens` 限制 |

**面试一句话**：反射慢在"每次调用都要做访问检查和动态解析"，所以框架都会缓存 `Method` 对象；业务代码里不该用反射做高频调用。

## 6. 动手任务 A–C（30 分钟）

### A. 跑通三个 Demo

把 `ReflectBasicDemo`、`ReflectOperateDemo`、`AnnotationDemo` 各建一个文件跑通，确认输出和注释一致。

### B. 改造：让反射读配置文件

建一个 `config.properties`：

```properties
targetClass=ReflectOperateDemo$User
```

用 `Properties` 读出来（W4 学过），再 `Class.forName` 创建对象、调用 `sayHello`。

> 这就是 Spring 的 `application.properties` 里写 bean 类名的极简版。

### C. 观察 `getMethods` 与 `getDeclaredMethods` 的差别

对 `AnnotationDemo.Calculator` 分别调用 `getMethods()` 和 `getDeclaredMethods()`，打印方法名，数一下个数差在哪（提示：`getMethods` 里会有 `Object` 继承来的方法）。

## 7. M2 收官总测（90 分钟，闭卷）

### 规则

| 项 | 要求 |
| --- | --- |
| 试卷 | [`卷1-干净版试卷.md`](自检/卷1-干净版试卷.md)（**不含答案**，60 题单选） |
| 时间 | 90 分钟，到点停笔，未答按错 |
| 闭卷 | 不查笔记、不问 AI、不看原卷解析 |
| 答题 | 新建 `study/plans/Java/自检/答卷-12-01.md`，只写 `1-30`、`31-60` 两段字母 |
| 不会就猜 | 蒙对的题在订正时按错题处理 |

> ⚠️ 原来那份 `卷1-JavaSE综合60题.md` 的题干后面带着答案字母（你之前对答案时留下的），**直接拿它做测试等于开卷**。所以我生成了干净版，专门给你闭卷用。

### 判分与判定

| 分数 | 判定 | 后续动作 |
| --- | --- | --- |
| ≥ 48 | **M2 通过** | 直接进 W6 |
| 42–47 | 有条件通过 | 把错题按模块归类，12/02 晚上补 1 小时再复测错题 |
| < 42 | 不通过 | 挑错得最多的 2 个模块，12/02–12/03 各补 1.5 小时，12/03 晚复测 |

**分数不是目的**。这张卷子的真实用途是产出一张"**薄弱点清单**"——后面 Spring/MyBatis 面试会反复考这些。

### 订正（30 分钟）

1. 对答案：打开 `卷1-JavaSE综合60题.md` 的 details 逐题核。
2. 填这张表（**必须填，这是明天开始的复习依据**）：

| 模块 | 题号范围 | 得分 | 错题号 | 错因分类（没学过/记混/理解错） |
| --- | --- | --- | --- | --- |
| 一 基础语法 | 1–8 | **8/8** | — | — |
| 二 面向对象 | 9–16 | **6/8** | 14、15 | 记混（静态块说成在构造之后）+ 没学过（内部类访问局部变量） |
| 三 集合 | 17–24 | **7/8** | 21 | 理解错（把 fail-fast 当成越界异常） |
| 四 异常 | 25–32 | **7/8** | 29 | 记混（以为"运行时不执行后者"，实际编译就报错） |
| 五 泛型 | 33–40 | **8/8** | — | — |
| 六 IO | 41–48 | **5/8** | 41、42、47 | 没学过（NIO 三件套）+ 记混（readLine 结束返回 null、中文优先字符流） |
| 七 多线程 | 49–54 | **6/6** | — | — |
| 八 反射注解 | 55–60 | **5/6** | 59 | 记混（@Retention 记成 CLASS） |
| **合计** | | **52/60** | 8 题 | **≥48 → M2 通过** |

3. 写三条"最该补的洞"，每条一句话。

## 8. 收尾（10 分钟）

```bash
git add -A
git commit -m "docs: W5 D6 反射速通 + M2 总测答卷（XX/60）"
```

然后在 `study/plans/PROGRESS.md` 里：

- W5 行状态改 ✅，产出补 `day1–day6` 与 M2 分数
- 里程碑 M2 打勾或标"有条件通过"
- 日志补 12/01 一行（得分 + 三条薄弱点）

## 9. 明天预告

**12/02（三）：W6 D1 JavaWeb 开始**——HTTP 协议、Tomcat、第一个 Servlet。

这是整个计划里"**从 JavaSE 跨到 Web**"的一步，也是最容易卡环境的一天（Maven 工程、Tomcat 配置、端口占用）。建议今晚提前把 IDEA 和 Tomcat 装好，明天一上来就写代码，不要花两小时在配环境上。

具体怎么装、怎么建 Maven Web 工程，明天讲义里会一步一步给。

## 附：批改与点评（12/01 阅）

> 你的答案写在 `Java/自检/卷1-干净版试卷.md` 的题干行尾（60 题全填），没另建答卷文件——不影响判分，已按题干行尾字母逐题核对。
> 判分依据是 `卷1-JavaSE综合60题.md` 里 details 的参考答案与解析（**不是**题干后面那串旧字母，那串是之前对答案留下的、有错）。

### 一、总分

| 模块 | 题号 | 得分 | 错题 |
| --- | --- | --- | --- |
| 一 基础语法 | 1–8 | 8/8 | — |
| 二 面向对象 | 9–16 | 6/8 | 14、15 |
| 三 集合 | 17–24 | 7/8 | 21 |
| 四 异常 | 25–32 | 7/8 | 29 |
| 五 泛型 | 33–40 | 8/8 | — |
| 六 IO | 41–48 | 5/8 | 41、42、47 |
| 七 多线程 | 49–54 | 6/6 | — |
| 八 反射注解 | 55–60 | 5/6 | 59 |
| **合计** | 1–60 | **52/60（86.7%）** | **8 题** |

**结论：52 ≥ 48 → M2 通过。** 而且这次是**闭卷**考的，含金量比前几次按天练习题高得多。

值得单独说一句：模块七（多线程）6/6 全对、模块五（泛型）8/8 全对、模块一（基础语法）8/8 全对——这三块是你这一个月最扎实的地方，尤其多线程是这轮补课里最难的一块，闭卷满分说明你是真懂了，不是背的。

### 二、逐题批注（8 题）

| 题 | 你选 | 正确 | 一句话说明 |
| --- | --- | --- | --- |
| 14 | A | **B** | 静态块属于"类加载"，`new` 之前就跑完了，不可能排在构造后面。顺序是：父静态 → 子静态 → 父实例块/构造 → 子实例块/构造。你选 A 把静态块放到了最后。 |
| 15 | A（static） | **B** | 局部内部类能访问方法的局部变量，是因为编译器把变量**拷贝**进了内部类（捕获），所以要求它**不再变**：final 或 effectively final。跟 static 没关系。 |
| 21 | D（IndexOutOfBounds） | **B** | `foreach` 底层是迭代器，`list.remove` 改了 `modCount`，下次 `next()` 时校验不一致 → `ConcurrentModificationException`。越界异常是 `get(index)` 越界才抛。 |
| 29 | C | **B** | 父类异常 `Exception` 在前会把 `IOException` 全吃掉，后面的 `catch` 永远到不了 → **编译错误**（unreachable catch block），不是"运行时跳过"。你选 C 是把它当成运行时行为了。 |
| 41 | D（FileOutputStream） | **B** | 读中文文本用**字符流**（`FileReader`/`BufferedReader`），它会按编码把字节解码成字符。`FileOutputStream` 是写字节的，读中文会拿到半个字符的字节。 |
| 42 | C（-1） | **B** | `-1` 是**字节流** `read()` 的结束标志；`readLine()` 返回 `String`，结束只能是 `null`。一个是 int，一个是 String，别混。 |
| 47 | A | **B** | A 是**传统 IO**（字节流/字符流）。NIO 三件套是 `Channel` / `Buffer` / `Selector`。 |
| 59 | B（CLASS） | **C** | `SOURCE` 编译就丢；`CLASS` 留在 class 文件但**运行时读不到**；要反射读注解必须是 `RUNTIME`。Spring 的注解全是 RUNTIME。 |

### 三、三条最该补的洞（按优先级）

1. **IO 的"流"分两类、两种结束标志**（41、42）——字节流 `read()` 返回 `-1`，字符流 `readLine()` 返回 `null`；读写文本用字符流、读写二进制用字节流。这是面试第一问"讲讲 IO"的骨架。
2. **类的初始化顺序**（14）——静态块在"类加载"阶段，早于任何对象创建；记忆锚点：**静态属于类，实例属于对象，类先于对象存在**。
3. **受检异常的"编译期"属性**（29）——catch 的顺序问题、throws 的宽度问题，都是**编译期**报错，不是运行时行为。凡是"异常能不能捕获/顺序对不对"的题，先想"编译器过不过"。

### 四、给明天的建议

这 8 题里有 5 题（14、21、29、41、42）属于"**知道知识点，但把它归错了阶段/类型**"——和前几天批改的规律一致：**主干全对，边界记混**。

12/02 开始进 JavaWeb，这 8 个洞不会挡路（都不在 Web 里），但 41/42 会马上用到：写 Servlet 返回 JSON 时，`response.getWriter()` 就是字符流。所以明天开工前花 10 分钟把 41、42 两题重读一遍就够。
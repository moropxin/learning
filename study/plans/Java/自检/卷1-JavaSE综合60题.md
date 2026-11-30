# 卷1 · JavaSE 综合 60 题（**12/01 M2 收官总测用**）

> ⚠️ **使用时间已调整**：本卷原计划 11/09（W3 D1）先考再补，实际黑马课程只讲到基础语法/面向对象，集合及之后（集合、异常、IO、多线程、反射）都还没学，直接做只会大面积"没学过"。
> 现改为：**W3–W6 先补课，W6（12/06）JavaSE 收官时用本卷总测**，结果填进 `PROGRESS.md` 的「JavaSE 补课自检」表。W3–W6 期间**不要提前做**，否则总测就失去意义。
> 之前已经填过的答案保留在文件里不影响，W6 重做时请用新的一版对照。

---

> **做卷时只做一件事：把 JavaSE 的真实水平量出来。**
> 90 分钟闭卷做完，40 分钟订正，25 分钟算法，25 分钟填表提交。不许查资料、不许问 AI、不许翻笔记——**今天查一次，下周就多补一个模块**。
>
> 为什么先考试再补：你「Java 最新版」看完了，但"看完"和"会"之间差着一整个维度。60 道题会告诉你差在哪，而不是凭感觉猜"我集合好像还行"。

## 0. 今天的 3 小时怎么分

| 时段 | 分钟 | 做什么 | 产出 |
| --- | --- | --- | --- |
| 闭卷 | 90 | 60 题，计时，一次做完不停 | 卷面答案 |
| 订正 | 40 | 对答案 + 逐题写错因 | 8 个模块得分 |
| 算法 | 25 | 力扣 1 题（数组/哈希） | AC 记录 |
| 收尾 | 25 | 填 `PROGRESS.md` + commit + 写 D2 待办 | 提交完成 |

> 计时规则：**90 分钟到点就停笔**，没做完的题记作"未答（=错）"。真实笔试就是这样，超时的分不算分。

## 1. 考试规则

1. **闭卷**：不查浏览器、不看笔记、不问 AI。有任何疑问先标记，做完再查。
2. **单选**：每题只有一个正确答案，不写多选。
3. **先扫一遍**：前 3 分钟把 60 题扫一遍，把"一眼会"和"要想想"的分开，先做会的。
4. **不会就猜**：不许空着，猜错的题在订正时标"蒙对/蒙错"，蒙对的题按错题处理（它暴露的是知识空缺）。

## 2. 试卷（60 题，满分 60）

### 模块一 · 基础语法与流程控制（8 题）

**1.** `int i = 0; i = i++;` 执行后 `i` 的值是： A
A. 0　B. 1　C. 2　D. 编译错误

**2.** 下列**不能**作为 `switch` 表达式类型的是： B
A. `String`　B. `enum`　C. `long`　D. `char`

**3.** `byte b = 1; b = b + 1;` 的结果是：A
A. `b` 变成 2　B. 编译错误，需强制转换　C. 运行时溢出　D. `b` 变成 0

**4.** `System.out.println(1 + 2 + "3" + 1 + 2);` 输出：B
A. `12312`　B. `3312`　C. `333`　D. `1233`

**5.** `float[] arr = new float[3];` 后 `arr[0]` 的值是：B
A. `0`　B. `0.0`　C. `0.0f`　D. `null`

**6.** 关于 `for (int i = 0; i < 3; i++) {}` 中的 `i`，正确的是：B
A. 循环结束后仍可访问　B. 作用域仅限循环体　C. 是成员变量　D. 是 static 变量

**7.** `Integer a = 127, b = 127; System.out.println(a == b);` 输出：A
A. `true`　B. `false`　C. 编译错误　D. 运行时异常

**8.** `Integer a = 128, b = 128; System.out.println(a == b);` 输出：C
A. `true`　B. `false`　C. 编译错误　D. 随机

### 模块二 · 面向对象（8 题）

**9.** 两个方法只有返回值类型不同，其他完全相同，这叫： A
A. 方法重载　B. 方法重写　C. 编译错误　D. 合法但不可调用

**10.** 抽象类可以有构造方法吗？ A
A. 不能，抽象类不能实例化　B. 能，供子类 `super()` 调用　C. 能，但必须是 `private`　D. 只能有静态构造

**11.** 接口中定义 `int a = 1;`，该字段的隐式修饰符是：B
A. `public static final`　B. `public final`　C. `static`　D. `public`

**12.** `Animal a = new Dog(); a.sound();` 调用的是：B
A. `Animal` 的 `sound()`　B. `Dog` 的 `sound()`　C. 编译错误　D. 取决于 `sound` 是否 `static`

**13.** 父类 `static` 方法与子类同名同参方法的关系是：A
A. 重写　B. 隐藏（不发生多态）　C. 编译错误　D. 重载

**14.** 子类对象创建时，下列执行顺序正确的是：B
A. 父类构造 → 子类构造 → 父类静态块 → 子类静态块
B. 父类静态块 → 子类静态块 → 父类实例块/构造 → 子类实例块/构造
C. 子类静态块 → 父类静态块 → 子类构造 → 父类构造
D. 全部静态块先执行，顺序随机

**15.** 局部内部类要访问所在方法的局部变量，该变量必须：B
A. 是 `static`　B. 是 `final` 或 effectively final　C. 是 `public`　D. 无要求

**16.** `final` 修饰引用类型变量 `final List<String> list`，意味着：B
A. 不能调用 `list.add()`　B. 不能重新赋值 `list = ...`，但可以 `add`　C. 元素也不能修改　D. 等同于 `const`

### 模块三 · 集合框架（8 题）

**17.** `ArrayList` 无参构造后的默认容量与扩容倍数分别是：A
A. 10、1.5 倍　B. 10、2 倍　C. 16、1.5 倍　D. 0、2 倍

**18.** `HashMap` 默认初始容量、负载因子、链表转红黑树的阈值分别是：A
A. 16、0.75、8　B. 16、0.75、6　C. 16、0.8、8　D. 8、0.75、8

**19.** JDK 1.8 的 `HashMap` 在链表转红黑树后，节点数小于多少时退化回链表？B
A. 8　B. 6　C. 4　D. 不退化

**20.** 自定义对象作为 `HashMap` 的 key，必须重写：C
A. 只需 `hashCode`　B. 只需 `equals`　C. `hashCode` 和 `equals` 都要　D. 实现 `Comparable`

**21.** 用 `for (String s : list)` 遍历时调用 `list.remove(s)` 会：B
A. 正常删除　B. 抛 `ConcurrentModificationException`　C. 静默失败　D. 抛 `IndexOutOfBoundsException`

**22.** 频繁随机访问 `get(i)`，应选：B
A. `LinkedList`　B. `ArrayList`　C. `HashSet`　D. `TreeSet`

**23.** `HashSet` 的底层实现是：B
A. 数组　B. `HashMap`　C. `TreeMap`　D. 链表

**24.** `TreeSet` 对元素排序依赖：C
A. `hashCode()`　B. `equals()`　C. `Comparable` 或构造时传入的 `Comparator`　D. 插入顺序

### 模块四 · 异常（8 题）

**25.** 下列属于**受检异常**（checked）的是：C
A. `NullPointerException`　B. `IllegalArgumentException`　C. `IOException`　D. `ClassCastException`

**26.** `try` 块中 `return` 了，`finally` 还会执行吗？B
A. 不会　B. 会　C. 只有抛异常时才执行　D. 编译错误

**27.** `try { return 1; } finally { return 2; }` 的返回值是：B
A. 1　B. 2　C. 编译错误　D. 运行时异常

**28.** `try-with-resources` 要求资源类实现：A
A. `Serializable`　B. `Cloneable`　C. `AutoCloseable`　D. `Runnable`

**29.** `catch (Exception e)` 写在 `catch (IOException e)` 之前会：B
A. 正常　B. 编译错误（已捕获）　C. 运行时不执行后者　D. 警告

**30.** 子类重写父类方法时，抛出的异常：A
A. 可以更宽　B. 不能比父类更宽（可以更窄或不抛）　C. 必须完全相同　D. 无限制

**31.** `Error` 与 `Exception` 的区别是：B
A. 没有区别　B. `Error` 是程序无法处理的严重问题，不应 `catch`　C. `Error` 是受检异常　D. `Exception` 都不能捕获

**32.** `catch (IOException | SQLException e)` 的合法前提是：B
A. 两者有继承关系　B. 两者不能有继承关系　C. 必须都是 `RuntimeException`　D. 必须都是 `Error`

### 模块五 · 泛型（8 题）

**33.** 泛型在运行时会：A
A. 保留完整类型信息　B. 类型擦除，`List<String>` 运行时是 `List`　C. 转成 `Object[]`　D. 生成新类

**34.** 下列编译**不通过**的是：B
A. `List<Object> l = new ArrayList<Object>();`
B. `List<Object> l = new ArrayList<String>();`
C. `List<String> l = new ArrayList<>();`
D. `List<?> l = new ArrayList<String>();`

**35.** `List<? extends Number>` 的典型用法是：C
A. 只能写（add）　B. 主要用来读（取出的元素可当 `Number` 用）　C. 既能读又能写任意 `Number`　D. 不能读

**36.** `List<? super Integer>` 中：AV
A. 可以 `add(new Integer(1))`　B. 不能 `add` 任何东西　C. 取出元素可直接当 `Integer`　D. 只能 `add(null)` 以外的都不行

**37.** 下列**非法**的是：B
A. `class Box<T> {}`　B. `<T> T foo(T t) { return t; }`　C. `new T()`　D. `Box<String> b = new Box<>();`

**38.** 静态方法中使用类上声明的泛型参数 `T`：C
A. 可以　B. 不可以，需在方法上单独声明 `<T>`　C. 可以但需 `static<T>`　D. 只在 1.8 前不可以

**39.** `List<?>` 类型的引用可以：C
A. `add("a")`　B. `add(null)`　C. 只能 `add(null)`，其余不能　D. 什么都不能做

**40.** 泛型参数不能是：B
A. `String`　B. `Integer`　C. `int`　D. 自定义类

### 模块六 · IO（8 题）

**41.** 处理中文文本文件，最应优先使用：B
A. `FileInputStream`　B. `FileReader` / `BufferedReader`　C. `RandomAccessFile`　D. `FileOutputStream`

**42.** `BufferedReader.readLine()` 读到文件末尾时返回：A
A. `""`　B. `null`　C. `-1`　D. 抛异常

**43.** `new FileWriter(file)` 与 `new FileWriter(file, true)` 的区别是：A
A. 前者覆盖、后者追加　B. 前者追加、后者覆盖　C. 无区别　D. 后者会加 BOM

**44.** 使用缓冲流写文件后忘记 `flush()`/`close()` 可能：B
A. 无影响　B. 数据留在缓冲区未落盘　C. 文件被删除　D. 抛 `IOException`

**45.** 让一个类可被序列化，需要：B
A. 继承 `Object`　B. 实现 `Serializable`（标记接口）　C. 重写 `writeObject`　D. 加 `@Serial`

**46.** 被 `transient` 修饰的字段：A
A. 参与序列化　B. 不参与序列化　C. 序列化为 `null`　D. 编译错误

**47.** NIO 的三大核心组件是：A
A. `InputStream`/`OutputStream`/`Reader`
B. `Channel`/`Buffer`/`Selector`
C. `File`/`Path`/`Files`
D. `Socket`/`ServerSocket`/`DatagramSocket`

**48.** `System.out` 的类型是：B
A. `PrintWriter`　B. `PrintStream`（字节流）　C. `FileOutputStream`　D. `BufferedWriter`

### 模块七 · 多线程与并发（8 题）

**49.** 相比 `Runnable`，`Callable` 的特点是：B
A. 有返回值、可抛受检异常　B. 不能配合线程池　C. 只能 `start()` 启动　D. 无区别

**50.** 线程状态中，`BLOCKED` 与 `WAITING` 的区别是：B
A. 无区别　B. `BLOCKED` 等锁，`WAITING` 等 `notify`/`join` 等显式唤醒　C. `WAITING` 等锁　D. 都是终止态

**51.** `static synchronized` 方法锁的是：B
A. `this`　B. 该类的 `Class` 对象　C. 任意对象　D. 不锁

**52.** `volatile` 能保证：B
A. 原子性　B. 可见性和有序性，不保证原子性　C. 只保证原子性　D. 互斥

**53.** `ThreadPoolExecutor` 的核心参数**不**包括：A
A. `corePoolSize`　B. `maximumPoolSize`　C. `keepAliveTime`　D. `threadPriority`

**54.** 线程池拒绝策略**不**包括：D
A. `AbortPolicy`　B. `CallerRunsPolicy`　C. `DiscardOldestPolicy`　D. `BlockPolicy`

**55.** `wait()` 与 `sleep()` 的关键区别是：B
A. 都会释放锁　B. `wait` 释放锁、`sleep` 不释放　C. `sleep` 释放锁　D. 都必须持有锁

**56.** `CountDownLatch` 与 `CyclicBarrier` 的区别是：B
A. 无区别　B. `CountDownLatch` 一次性、`CyclicBarrier` 可循环复用　C. `CyclicBarrier` 只能一个线程　D. 都是锁

### 模块八 · 反射与注解（4 题）

**57.** 获取 `Class` 对象的方式**不**包括：C
A. `obj.getClass()`　B. `String.class`　C. `Class.forName("java.lang.String")`　D. `new Class()`

**58.** `getDeclaredMethod` 与 `getMethod` 的区别是：C
A. 无区别　B. `getMethod` 只找 public 且含继承，`getDeclaredMethod` 找本类所有（含 private）不含继承　C. 前者含继承　D. 后者找不到私有方法

**59.** 注解要被反射读取，`@Retention` 至少要是：B
A. `SOURCE`　B. `CLASS`　C. `RUNTIME`　D. 不需要

**60.** JDK 9+ 推荐通过反射创建实例的方式是：B
A. `clazz.newInstance()`　B. `clazz.getDeclaredConstructor().newInstance()`　C. `clazz.getConstructor()`　D. `Class.forName().newInstance()`

## 3. 订正与算分（40 分钟）

> 先自己对着附录答案算分，**再**看解析。顺序反了，解析会骗你以为"我本来就懂"。

1. 逐题批：对 = 1 分，错/空 = 0 分，**蒙对的也算 0 分**（在错题号后标 `*`）。
2. 按模块汇总，填进第 4 节的表。
3. 每道错题只写一句"错因"：**没学过 / 记混了 / 理解错**。这三类的补救方式完全不同：
   - 没学过 → 要专门补（可能进 P0）；
   - 记混了 → 进碎片八股，10 分钟能解决；
   - 理解错 → 必须重看那一个知识点，光背没用。

## 4. 得分汇总（填完同步到 `PROGRESS.md` 第三节）

| 模块 | 满分 | 得分 | 错题号 | 主要错因类型 |
| --- | --- | --- | --- | --- |
| 基础语法 / 流程控制 | 8 | | | |
| 面向对象 | 8 | | | |
| 集合框架 | 8 | | | |
| 异常 | 8 | | | |
| 泛型 | 8 | | | |
| IO | 8 | | | |
| 多线程 / 并发 | 8 | | | |
| 反射 / 注解 | 4 | | | |
| **合计** | **60** | | | |

### 判定

| 总分 | 结论 | 明天怎么办 |
| --- | --- | --- |
| ≥48（80%） | 底子扎实 | D2 照常手写 5 题，P0 只留 1 个模块 |
| 36–47 | 正常水平（多数人在这） | D2 照常，D3 按"错误多 × 面试高频"选 2 个 P0 |
| <36 | 需要减法 | D2 手写题减到 3 道，D3 起用整周补 2 个模块，JavaWeb 前端压到 3 天 |

> **别被低分打击**：这 60 题里有 20 多题是面试难度（HashMap 红黑树阈值、volatile、wait/sleep、类型擦除），刚看完课答不出来很正常。这个分数的作用是**排序**，不是**评价**。

## 5. 算法 25 分钟

| 题 | 主题 | 目标 | 状态 |
| --- | --- | --- | --- |
| 力扣 1 题（两数之和 / 存在重复元素 / 移动零） | 数组 + 哈希 | 10 分钟内 AC | |

> 卡 15 分钟就看题解，但**看完必须合上重写**。

## 6. 收尾（25 分钟）

1. 把第 4 节表格抄进 `study/plans/PROGRESS.md` 第三节（8 个模块的得分 + 错题号）。
2. 写今日日志：`2026-11-09 | Java 笔试 60 题：__/60 | 最弱：____ | 明天：5 道手写题`。
3. 提交：

```bash
git add -A
git -c user.name=moropxin -c user.email=482477665@qq.com commit -m "docs: W3 D1 Java 笔试 60 题（__/60）"
git pull --rebase && git push
```

4. **明天预告（D2 手写摸底）**：5 题——①`ArrayList` 去重排序 ②文件复制（字节流 + try-with-resources）③线程池提交 5 个任务并取结果 ④自定义异常 + 资源关闭 ⑤接口 + 多态做「支付方式」小设计。今天顺手确认 `java -version` 和 IDEA 能新建项目，别明天开局卡环境。

<details><summary><b>参考答案（做完再看）</b></summary>

### 模块一

1. **A**。`i = i++` 先把 `i` 的旧值 0 赋给临时变量，再自增到 1，最后把临时变量 0 赋回 `i` → 0。经典陷阱。
2. **C**。`switch` 支持 `byte/short/char/int`、`String`（1.7+）、`enum`；**不支持 `long/float/double/boolean`**。
3. **B**。`b + 1` 自动提升为 `int`，赋回 `byte` 需强转：`b = (byte)(b + 1);`。
4. **B**。从左到右：`1+2=3`（int）→ `3+"3"="33"` → 之后全是字符串拼接 `"331"+"2"="3312"`。
5. **C**。`float` 数组默认值是 `0.0f`（打印为 `0.0`）。`int[]` 才是 0。
6. **B**。`for` 初始化块里声明的变量作用域仅限该循环。
7. **A**。`Integer` 缓存 `-128~127`，127 在缓存内，两个引用指向同一对象 → `==` 为 `true`。
8. **B**。128 超出缓存范围，各自 `new` 一个对象 → 地址不同 → `false`。比较 `Integer` 永远用 `equals`。

### 模块二

9. **C**。只有返回值不同**不构成重载**（调用时无法区分），编译器直接报错。
10. **B**。抽象类可以有构造方法，供子类 `super(...)` 调用，只是不能 `new` 自己。
11. **A**。接口字段隐式 `public static final`，必须初始化。
12. **B**。编译看左边（能调 `sound`），运行看右边（执行 `Dog` 的实现）——这就是多态。
13. **B**。`static` 方法属于类，子类同名方法是**隐藏**，不参与多态；用父类引用调用仍执行父类版本。
14. **B**。父静态 → 子静态 → 父实例块/父构造 → 子实例块/子构造。（静态只加载一次）
15. **B**。JDK 8 起只需 effectively final（不必显式写 `final`），本质是**值捕获**（拷贝）。
16. **B**。`final` 锁的是**引用**不能变，对象内容仍可改。`list.add()` 合法。

### 模块三

17. **A**。`ArrayList` 默认 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`，首次 `add` 才扩到 10；之后扩容 `oldCapacity + (oldCapacity >> 1)` = 1.5 倍。
18. **A**。容量 16、负载因子 0.75、链表长度 ≥8 且数组长度 ≥64 时转红黑树（不足 64 先扩容）。
19. **B**。`UNTREEIFY_THRESHOLD = 6` 时退化回链表（8 转树、6 退链，留 2 的缓冲防抖动）。
20. **C**。只重写 `equals` 会导致 hash 不同、落不到同一个桶里，`get` 永远拿不到。规则：**equals 相等则 hashCode 必须相等**。
21. **B**。`foreach` 用的是 `Iterator`，`list.remove` 修改 `modCount` → 迭代器 `checkForComodification` 抛 `ConcurrentModificationException`。正确做法：`Iterator.remove()` 或 `removeIf`。
22. **B**。`ArrayList` 底层数组，随机访问 O(1)；`LinkedList` 是 O(n)。
23. **B**。`HashSet` 内部 `private transient HashMap<E,Object> map`，值统一放一个 `PRESENT` 占位对象。
24. **C**。`TreeSet` 底层 `TreeMap`，靠 `compareTo` / `Comparator` 排序；与 `hashCode`/`equals` 无关。

### 模块四

25. **C**。`IOException` 及其子类（除 `RuntimeException` 分支）是受检异常；A、B、D 都是 `RuntimeException` 子类。
26. **B**。`finally` 一定执行，只有 `System.exit()`、JVM 崩溃、断电等极端情况例外。
27. **B**。`finally` 里的 `return` 会**覆盖** `try` 里的 `return`（还会吞掉异常）——禁止这么写。
28. **C**。`AutoCloseable`（`Closeable` 是它的子接口）。资源必须可实现自动关闭，否则编译不过。
29. **B**。父类异常在前会"捕获所有"，后面的 `catch` 永远到不了 → 编译错误（unreachable catch block）。
30. **B**。重写方法抛出的异常不能比父类**更宽**（可以更窄、可以完全不抛），否则破坏多态契约。
31. **B**。`Error`（`OutOfMemoryError`、`StackOverflowError`）表示 JVM 层面的严重问题，程序无能为力，不该 `catch`。
32. **B**。多异常捕获要求类型之间**不能有继承关系**（否则子类会被父类吞掉），且 `e` 隐式为 `final`。

### 模块五

33. **B**。类型擦除：运行时 `List<String>`、`List<Integer>` 都是 `List`（泛型只在编译期检查）。
34. **B**。泛型**不变**（invariant）：`List<String>` 不是 `List<Object>` 的子类型。要兼容得用 `List<? extends Object>`。
35. **B**。`? extends` 是**上界通配符**，适合读（PECS 的 "Producer Extends"），不能 `add`（编译器不知道具体子类型）。
36. **A**。`? super` 是**下界通配符**，适合写（"Consumer Super"）；`add(Integer)` 合法，但取出的是 `Object`。
37. **C**。类型擦除后 `T` 变成 `Object`，无法 `new T()`；也不能 `new T[]`、不能 `instanceof List<String>`。
38. **B**。静态成员属于类、不属于实例，无法使用类上的泛型参数，必须在方法签名上单独声明 `<T>`。
39. **C**。`List<?>` 唯一能 `add` 的是 `null`（因为 `null` 是所有引用类型的值）；读出来只能当 `Object`。
40. **C**。泛型参数必须是引用类型，`int` 要用 `Integer`（自动装箱）。

### 模块六

41. **B**。字符流按编码解码，处理中文不乱码；`FileInputStream` 是字节流，直接读中文会得到半个字符的字节。
42. **B**。`readLine()` 返回 `null` 表示流结束（返回 `""` 表示读到空行）。
43. **A**。`FileWriter(file)` 默认覆盖，`FileWriter(file, true)` 追加。
44. **B**。缓冲流数据在内存缓冲里，不 `flush`/`close` 就不会落盘（`close` 会隐式 `flush`）。try-with-resources 能自动关。
45. **B**。`Serializable` 是**标记接口**，没有方法，只是告诉 JVM"这个类可序列化"。
46. **B**。`transient` 字段不参与序列化，反序列化后是默认值（如 `null`/0）。用于密码、连接等敏感或不可序列化字段。
47. **B**。NIO：`Channel`（双向通道）、`Buffer`（缓冲区，读写都经过它）、`Selector`（多路复用）。面向缓冲区而非流。
48. **B**。`System.out` 是 `PrintStream`（字节流，内部有编码处理），`System.err` 也是。

### 模块七

49. **A**。`Callable<V>.call()` 有返回值、可抛受检异常，配 `Future` 使用；`Runnable.run()` 无返回值。
50. **B**。`BLOCKED` = 等 `synchronized` 锁；`WAITING` = 等 `notify`/`join`/`park` 等显式唤醒（无超时）；`TIMED_WAITING` 是带超时的等待。
51. **B**。`static synchronized` 锁当前类的 `Class` 对象；非静态 `synchronized` 锁 `this`。
52. **B**。`volatile` 保证可见性（写立刻刷主存、读从主存读）+ 禁止指令重排，但 `i++` 仍非原子 → 计数必须用 `AtomicInteger` 或加锁。
53. **D**。7 个核心参数：`corePoolSize`、`maximumPoolSize`、`keepAliveTime`、`unit`、`workQueue`、`threadFactory`、`handler`。没有"优先级"。
54. **D**。四种拒绝策略：`AbortPolicy`（抛异常，默认）、`CallerRunsPolicy`（调用者线程执行）、`DiscardPolicy`（静默丢弃）、`DiscardOldestPolicy`（丢最老的）。
55. **B**。`wait()` 释放锁并进入等待队列（必须在 `synchronized` 内调用）；`sleep()` 不释放锁。这是面试必问。
56. **B**。`CountDownLatch` 是一次性的（计数到 0 不能重置）；`CyclicBarrier` 可循环复用（`reset()`）。

### 模块八

57. **D**。三种方式：`对象.getClass()`、`类名.class`、`Class.forName("全限定名")`。`new Class()` 不成立（构造器私有）。
58. **B**。`getMethod` 只拿 public 且**包含继承**的；`getDeclaredMethod` 拿本类**所有**（含 private）但**不含继承**。反射调用私有方法需 `setAccessible(true)`。
59. **C**。`RetentionPolicy`：`SOURCE`（编译丢弃）、`CLASS`（留在 class 文件，默认，运行时不可见）、`RUNTIME`（运行时可反射读取）。Spring 的注解几乎都是 `RUNTIME`。
60. **B**。`Class.newInstance()` 在 JDK 9 起标记废弃（会绕过受检异常检查），推荐 `getDeclaredConstructor().newInstance()`。

</details>

## 7. 面试一句话（今天先记住这句，D3 再展开）

> **HashMap 为什么线程不安全？**
> 因为它没有任何同步措施：JDK 1.7 采用头插法，多线程扩容时可能形成环形链表导致 CPU 100%；1.8 改成尾插法解决了成环，但仍会因为 `put` 时两个线程同时判断桶为空而覆盖数据，`size++` 也不是原子操作。所以并发场景要用 `ConcurrentHashMap`——1.8 用 `synchronized + CAS` 只锁桶头节点，而不是像 1.7 那样锁整个 Segment。

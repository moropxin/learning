# W5 D5 · 并发工具类与单例

> 2026-11-30（一）｜W5 第 5 天｜预计 3 小时

> 昨天学的是"线程怎么被管理"，今天学"**共享数据怎么被安全地改**"。
> 这一天代码量不大，但面试名词密度最高：`volatile`、CAS、`AtomicInteger`、`ConcurrentHashMap`、`CountDownLatch`、双重检查锁。
> 每个都要能一句话说清"**它解决什么问题**"——这是面试官真正在听的。

## 0. 今天会遇到的 8 个名词

| 名词 | 一句话 | 类比 |
| --- | --- | --- |
| 可见性 | 一个线程改了，另一个线程能看见 | 两个人在各自的小本子上记账，得有人抄到公屏 |
| `volatile` | 保证可见性 + 禁止重排序，**不保证原子性** | 挂牌公示，谁改都立刻贴出来 |
| 原子性 | 一步做完，中间不被打断 | 转账不能只扣不存 |
| CAS | "比较并交换"，无锁更新的底层动作 | 你先确认桌上还是那张 100，再换成 99 |
| `AtomicInteger` | 基于 CAS 的原子整数 | 带锁的计数器，但不用锁 |
| `ConcurrentHashMap` | 并发安全的 Map，锁粒度降到桶 | 每个货架一把小锁，不是整个仓库一把 |
| `CountDownLatch` | 等 N 个任务都完成再继续 | 等 5 个人到齐才开饭 |
| 双重检查锁（DCL） | 既延迟加载又线程安全的单例写法 | 门口看一次、进屋再看一次 |

## 1. 今天 3 小时怎么分

| 分钟 | 做什么 |
| --- | --- |
| 85 | 看课 + 读 §2–§6（重点是 `volatile` 的两个实验、DCL 为什么必须加 `volatile`） |
| 55 | 敲 5 个 Demo（可见性、原子性、ConcurrentHashMap、CountDownLatch、单例） |
| 25 | 算法 1 题 |
| 15 | 术语 + 练习 + commit |

## 2. `volatile`：保证可见性，**不**保证原子性

### 2.1 可见性问题（不加 volatile 会死循环）

```java
// 文件：VisibilityDemo.java
public class VisibilityDemo {

    // 去掉 volatile，这个程序大概率停不下来
    static volatile boolean stop = false;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            System.out.println("工作线程开始跑");
            long count = 0;
            while (!stop) {          // 读的是工作内存里的副本
                count++;
            }
            System.out.println("工作线程收到停止信号，count=" + count);
        }, "工作线程");

        worker.start();
        Thread.sleep(1000);

        stop = true;                 // 主线程改的是自己的副本
        System.out.println("主线程已把 stop 改为 true");

        worker.join(3000);
        System.out.println("工作线程是否已结束：" + !worker.isAlive());
    }
}
// 输出（加 volatile）：
// 工作线程开始跑
// 主线程已把 stop 改为 true
// 工作线程收到停止信号，count=123456789
// 工作线程是否已结束：true
//
// 输出（去掉 volatile，常见结果）：
// 工作线程开始跑
// 主线程已把 stop 改为 true
// 工作线程是否已结束：false     ← 工作线程还在死循环
```

**为什么**：每个线程有自己的一份工作内存（CPU 缓存/寄存器）。`stop = true` 只写进了主线程的副本，工作线程一直读自己那份 `false` 的缓存，永远不会停。`volatile` 的作用是**强制每次都去主内存读、改了立刻写回主内存**。

> 注意：这个死循环不一定 100% 复现（JIT 优化、CPU 缓存行为有关），但**这是真实存在的 bug 类型**，不能因为"我这跑没事"就不加。

### 2.2 原子性问题（加了 volatile 照样错）

```java
// 文件：VolatileNotAtomicDemo.java
import java.util.concurrent.CountDownLatch;

public class VolatileNotAtomicDemo {

    static volatile int count = 0;              // volatile 只管可见性

    public static void main(String[] args) throws InterruptedException {
        int threads = 10;
        int perThread = 1000;
        CountDownLatch latch = new CountDownLatch(threads);

        for (int i = 0; i < threads; i++) {
            new Thread(() -> {
                for (int j = 0; j < perThread; j++) {
                    count++;                    // 读 → 加一 → 写回，三步，可被打断
                }
                latch.countDown();
            }).start();
        }

        latch.await();
        System.out.println("期望：" + (threads * perThread) + "，实际：" + count);
    }
}
// 输出：
// 期望：10000，实际：9xxx      ← 每次都少一点
```

**`count++` 不是一步**：读内存到寄存器 → 加一 → 写回内存，中间任何一步都可能被别的线程插进来。

**结论，背下来**：
> `volatile` 保证**可见性**和**有序性**（禁止指令重排），**不保证原子性**。要原子性用 `synchronized` 或 `AtomicInteger`。

## 3. `AtomicInteger` 与 CAS

```java
// 文件：AtomicDemo.java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicDemo {

    static AtomicInteger count = new AtomicInteger(0);

    public static void main(String[] args) throws InterruptedException {
        int threads = 10;
        int perThread = 1000;
        CountDownLatch latch = new CountDownLatch(threads);

        for (int i = 0; i < threads; i++) {
            new Thread(() -> {
                for (int j = 0; j < perThread; j++) {
                    count.incrementAndGet();     // 内部是 CAS 循环，无锁
                }
                latch.countDown();
            }).start();
        }

        latch.await();
        System.out.println("期望：" + (threads * perThread) + "，实际：" + count.get());
    }
}
// 输出：
// 期望：10000，实际：10000
```

### CAS 是什么

`incrementAndGet()` 内部大致是：

```java
// 伪代码，帮助理解 CAS 的逻辑
do {
    int old = get();                       // ① 读当前值
    int next = old + 1;                    // ② 算新值
} while (!compareAndSet(old, next));       // ③ 如果当前值还是 old 就换成 next，否则重来
```

`compareAndSet(期望值, 新值)` 是 CPU 层面的原子指令（`cmpxchg`）——**"比较"和"交换"是一步完成的**，中间不会被打断。所以不需要加锁。

**代价**：失败要重试（自旋）。并发极高时会一直转，消耗 CPU。

**ABA 问题**：值从 A 改成 B 又改回 A，CAS 以为"没变过"。解决用 `AtomicStampedReference`（带版本号）。这一条面试常问，知道概念即可。

## 4. `ConcurrentHashMap`：为什么不用 `Hashtable`

| 集合 | 线程安全 | 锁的粒度 | 并发度 |
| --- | --- | --- | --- |
| `HashMap` | 否 | 无 | 单线程快，多线程会坏（8.0 前甚至会死循环） |
| `Hashtable` | 是 | **整个表一把锁** | 所有操作串行，等于单线程 |
| `ConcurrentHashMap` | 是 | **桶级（JDK8 起用 `synchronized` 锁单个桶头）** | 不同桶可同时读写 |

**关键点**：`ConcurrentHashMap` 把锁从"整个仓库"缩小到"每个货架"。读写不同桶的线程互不阻塞。

```java
// 文件：ConcurrentMapDemo.java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

public class ConcurrentMapDemo {

    static final ConcurrentHashMap<String, Integer> WORD_COUNT = new ConcurrentHashMap<>();

    public static void main(String[] args) throws InterruptedException {
        int threads = 10;
        CountDownLatch latch = new CountDownLatch(threads);

        for (int i = 0; i < threads; i++) {
            new Thread(() -> {
                for (int j = 0; j < 1000; j++) {
                    // 复合操作必须用原子方法，不能 get 再 put
                    WORD_COUNT.merge("java", 1, Integer::sum);
                    // 也可以：WORD_COUNT.computeIfAbsent("k" + j, k -> 0);
                }
                latch.countDown();
            }).start();
        }

        latch.await();
        System.out.println("java 出现次数：" + WORD_COUNT.get("java"));
        System.out.println("map 大小：" + WORD_COUNT.size());
    }
}
// 输出：
// java 出现次数：10000
// map 大小：1
```

**坑**：`get` 之后再 `put` 不是原子的（两个线程可能都读到 1，都写 2）。复合操作必须用 `merge`/`compute`/`computeIfAbsent`/`putIfAbsent`。

## 5. `CountDownLatch`：等 N 个任务都完成

```java
// 文件：CountDownLatchDemo.java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

public class CountDownLatchDemo {

    public static void main(String[] args) throws InterruptedException {
        int workerCount = 5;
        CountDownLatch latch = new CountDownLatch(workerCount);

        for (int i = 1; i <= workerCount; i++) {
            final int id = i;
            new Thread(() -> {
                try {
                    Thread.sleep(id * 300L);          // 模拟不同耗时
                    System.out.println("任务 " + id + " 完成");
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    latch.countDown();                 // 完成一个，计数减一
                }
            }).start();
        }

        System.out.println("主线程等所有任务…");
        boolean done = latch.await(5, TimeUnit.SECONDS);   // 等计数归零
        System.out.println("是否全部完成：" + done);
        System.out.println("主线程继续执行");
    }
}
// 输出：
// 主线程等所有任务…
// 任务 1 完成
// 任务 2 完成
// 任务 3 完成
// 任务 4 完成
// 任务 5 完成
// 是否全部完成：true
// 主线程继续执行
```

**和 `join()` 的区别**：`join()` 是"等某个**线程**结束"，`CountDownLatch` 是"等 N 个**事件**发生"——一个线程可以 `countDown()` 多次，也可以是别的线程替你 `countDown()`。

**注意**：`CountDownLatch` 的计数**不能重置**，只能用一次。要重复用 `CyclicBarrier`。

## 6. 单例：四种写法与 DCL 里的 `volatile`

### 6.1 饿汉（最简单，推荐）

```java
// 文件：SingletonHungry.java
public class SingletonHungry {

    private static final SingletonHungry INSTANCE = new SingletonHungry();

    private SingletonHungry() {}                 // 私有构造器，外面 new 不了

    public static SingletonHungry getInstance() {
        return INSTANCE;
    }

    public void hello() {
        System.out.println("饿汉单例：" + this.hashCode());
    }

    public static void main(String[] args) {
        SingletonHungry a = SingletonHungry.getInstance();
        SingletonHungry b = SingletonHungry.getInstance();
        a.hello();
        System.out.println("是同一个对象：" + (a == b));
    }
}
// 输出：
// 饿汉单例：12345678
// 是同一个对象：true
```

类加载时就创建，**天生线程安全**（JVM 保证类初始化只执行一次）。缺点：不用也会创建（浪费一点点，实际可忽略）。

### 6.2 懒汉（错误写法，别用）

```java
// 文件：SingletonLazyWrong.java
public class SingletonLazyWrong {

    private static SingletonLazyWrong instance;

    private SingletonLazyWrong() {}

    public static SingletonLazyWrong getInstance() {
        if (instance == null) {                  // ❌ 两个线程可能同时判空
            instance = new SingletonLazyWrong(); // ❌ 都可能执行，创建两个
        }
        return instance;
    }
}
```

### 6.3 双重检查锁（DCL）——`volatile` 在这里必须加

```java
// 文件：SingletonDcl.java
public class SingletonDcl {

    // volatile 不能省！原因见下面的 ①②③
    private static volatile SingletonDcl instance;

    private SingletonDcl() {
        System.out.println("构造器执行了（只应出现一次）");
    }

    public static SingletonDcl getInstance() {
        if (instance == null) {                          // 第一次检查：多数情况直接返回，不用进锁
            synchronized (SingletonDcl.class) {
                if (instance == null) {                  // 第二次检查：防重复创建
                    instance = new SingletonDcl();       // 这一步"不是原子的"
                }
            }
        }
        return instance;
    }

    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            new Thread(() -> System.out.println(SingletonDcl.getInstance().hashCode())).start();
        }
    }
}
// 输出：
// 构造器执行了（只应出现一次）
// 87654321（10 个线程打印的 hash 完全相同）
```

**为什么 `instance` 必须 `volatile`**（面试必答）：

`instance = new SingletonDcl();` 在字节码层面是三步：
1. 分配内存
2. 调用构造器初始化对象
3. 把引用赋给 `instance`

**第 2 步和第 3 步可能被指令重排**。如果线程 A 执行成 1→3→2，此时 `instance` 已经**非 null 但对象还没初始化完**；线程 B 走到第一次检查发现 `instance != null`，直接返回了这个"半成品"，后续用它就会 `NullPointerException`。

`volatile` 禁止这种重排序，保证"初始化完成后才赋值"。

### 6.4 静态内部类（优雅，推荐）

```java
// 文件：SingletonHolder.java
public class SingletonHolder {

    private SingletonHolder() {
        System.out.println("构造器执行了");
    }

    private static class Holder {                    // 只有被调用时才加载
        private static final SingletonHolder INSTANCE = new SingletonHolder();
    }

    public static SingletonHolder getInstance() {
        return Holder.INSTANCE;                      // 类加载是 JVM 保证线程安全的
    }

    public static void main(String[] args) {
        System.out.println("还没调用 getInstance");
        System.out.println(SingletonHolder.getInstance().hashCode());
        System.out.println(SingletonHolder.getInstance().hashCode());
    }
}
// 输出：
// 还没调用 getInstance
// 构造器执行了
// 12345678
// 12345678
```

**兼顾"饿汉的线程安全"和"懒汉的延迟加载"**，不需要 `volatile`，也没有锁开销。实际项目里最推荐这一种。

（还有一种「枚举单例」，`enum Singleton { INSTANCE; }`，天然防反射和反序列化破坏，知道即可。）

## 7. 动手任务 A–D（55 分钟）

### A. 亲眼见一次可见性问题

跑 `VisibilityDemo`，**把 `volatile` 去掉**再跑。反复 3 次，记录每次"工作线程是否已结束"是 true 还是 false。

| 次数 | 去掉 volatile 后是否结束 |
| --- | --- |
| 1 | false |
| 2 | true |
| 3 | false |

> 如果三次都结束了，说明你的 CPU/JIT 没触发优化——这**不代表代码对**。这个实验的意义是让你知道"不加 volatile 有不小的概率出错"，而不是"测一次没事就可以不加"。

### B. 用 `AtomicInteger` 换掉 `synchronized`

跑 `VolatileNotAtomicDemo`（结果 < 10000），再跑 `AtomicDemo`（结果 = 10000）。在纸上写：`count++` 的读、加、写分别可能在哪里被打断。

### C. `ConcurrentHashMap` 的复合操作坑

把 `ConcurrentMapDemo` 里的 `merge` 改成：

```java
Integer old = WORD_COUNT.get("java");
WORD_COUNT.put("java", old == null ? 1 : old + 1);
```

再跑一次，看结果是不是 10000。**应该是小于 10000 的**——这就是"复合操作不是原子的"。

### D. 单例的线程安全验证

跑 `SingletonDcl`，确认构造器只打印一次、10 个 hash 相同。然后把 `volatile` 去掉，再跑几次（大概率仍然只打印一次——因为没有触发重排），最后回答：**"我去掉 volatile 也没出错，是不是可以不写？"**（答案在 §6.3）。

## 8. 练习（先写，再看答案）

### A. 判断（5 题）

**A1.** `volatile` 能保证 `count++` 的线程安全。

> 答：错，volatile保证可见性不保证原子性，复合操作仍不能保证线程安全

**A2.** `volatile` 能保证一个线程对变量的修改，其他线程立刻可见。

> 答：对

**A3.** `ConcurrentHashMap` 允许多个线程同时读、同时写不同的桶。

> 答：对，只锁桶头

**A4.** `CountDownLatch` 的计数减到 0 之后可以重新设置再复用。

> 答：错，一次性的

**A5.** DCL 单例里 `instance` 不加 `volatile` 也可能正确，所以可以省。

> 答：错，可能重排造成NPE，可以省但风险高

### B. 选择（5 题）

**B1.** `volatile` 保证的是：
A. 原子性 + 可见性　B. 可见性 + 有序性　C. 只有原子性　D. 只有有序性

> 答：B

**B2.** `AtomicInteger.incrementAndGet()` 底层靠什么保证原子性？
A. `synchronized`　B. `Lock`　C. CAS 指令　D. 数据库事务

> 答：B

**B3.** `Hashtable` 和 `ConcurrentHashMap` 的核心区别是：
A. 前者不允许 null，后者允许　B. 前者锁整表，后者锁桶　C. 前者线程安全，后者不安全　D. 没有区别

> 答：B

**B4.** `CountDownLatch(5)` 中，主线程调 `await()`，第 3 个线程调 `countDown()` 之后：
A. 主线程立刻继续　B. 主线程继续等，计数变为 4　C. 抛异常　D. 计数重置为 5

> 答：B

**B5.** 静态内部类单例为什么线程安全？
A. 用了 `synchronized`　B. 用了 `volatile`　C. JVM 保证类初始化只执行一次　D. 不需要线程安全

> 答：C

### C. 简答（3 题）

**C1.** `volatile` 和 `synchronized` 的区别是什么？各解决什么问题？

> 答：volatile只保证可见性和排序性，不加锁，不阻塞线程也不保证原子性。synchronized保证原子性和可见性，代价是会阻塞线程

**C2.** DCL 单例里，`instance` 为什么必须加 `volatile`？请从"字节码三步 + 指令重排"的角度说。

> 答：分配内存、调用构造器初始化、把引用赋值给instance，第二步和第三步可能会被指令重排，导致多线程状况下条件判断错误，导致NPE，而volatile禁止这种重排，保证初始化完才给别人看见

**C3.** 用 `ConcurrentHashMap` 做词频统计，为什么 `get` 完再 `put` 是错的？应该用什么方法？

> 答：get和put是两种独立操作，其中都可能被插入，应该用本就是复合的方法

<details>
<summary>参考答案</summary>

**A 判断**：A1 **错**（`volatile` 不保证原子性，`count++` 三步仍会被打断）｜A2 **对**｜A3 **对**｜A4 **错**（`CountDownLatch` 一次性，不能重置，要复用选 `CyclicBarrier`）｜A5 **错**（可能正确不代表可以省——重排一旦发生就是 NPE，属于"概率低但后果重"）

**B 选择**：B1 **B**｜B2 **C**｜B3 **B**｜B4 **B**（计数从 5 变 4，还差 2 个）｜B5 **C**

**C1**：`volatile` 是**轻量级**的，只保证可见性和禁止重排序，不加锁、不阻塞线程、也不保证原子性——适合"一个线程写、多个线程读"的状态标记（如 `stop` 标志）。`synchronized` 是**重量级**的，既保证原子性又保证可见性（进入/退出同步块会刷新工作内存），代价是会阻塞线程——适合"多个线程都要写"的复合操作。

**C2**：`instance = new SingletonDcl()` 分三步：①分配内存；②调用构造器初始化；③把引用赋给 `instance`。②和③可能被**指令重排**成①③②。如果线程 A 重排后执行到③（`instance` 已有引用），线程 B 在第一次检查看到 `instance != null`，直接返回这个**还没初始化完**的对象，使用时就是 NPE。`volatile` 禁止这种重排，保证"初始化完成后才让别人看见引用"。

**C3**：`get` 和 `put` 是两次独立操作，中间可能被插入。两个线程都读到 1，都算成 2 再写回，结果少了 1 次。应该用 `merge(key, 1, Integer::sum)`、`computeIfAbsent`、`compute`、`putIfAbsent` 这类**本身就是原子**的复合方法。

</details>

## 9. 高频坑

| 坑 | 说明 |
| --- | --- |
| 以为 `volatile` 能保证 `i++` 安全 | 最常见误解，`volatile` 只管可见性 |
| DCL 忘了 `volatile` | 概率低但会返回"半初始化对象" |
| `ConcurrentHashMap` 里 `get` + `put` | 复合操作不原子，必须用 `merge`/`compute` |
| `CountDownLatch` 想重复用 | 计数不能重置，会一直阻塞 |
| 用 `Hashtable` 代替 `ConcurrentHashMap` | 锁整表，并发退化为串行 |
| 单例用反射/反序列化破解 | 枚举单例可防，或加 readResolve |

## 10. 30 秒卡

- **`volatile` = 可见性 + 有序性，没有原子性**。
- **CAS**：比较并交换，一条 CPU 原子指令；`AtomicInteger` 靠它，无需加锁，失败自旋。
- **`ConcurrentHashMap`**：锁桶不锁表；复合操作用 `merge`/`compute`。
- **`CountDownLatch`**：等 N 个事件，一次性，不能重置。
- **DCL 必须 `volatile`**：防"引用已赋值、对象未初始化"的重排。

## 11. 今天要记的 3 个术语（写进术语表）

- 可见性 / 有序性 / 原子性 / 指令重排
- CAS / 自旋 / ABA 问题 / `AtomicInteger`
- 桶级锁 / `CountDownLatch` / DCL / 静态内部类单例

## 12. 面试一句话

> **`volatile` 和 `synchronized` 有什么区别？**
> "`volatile` 保证可见性和有序性，但不保证原子性——它适合一个线程写、多个线程读的状态标记，比如 `volatile boolean stop`。`synchronized` 既保证原子性又保证可见性，但会阻塞线程。典型对比是 `count++`：加 `volatile` 照样会少数字，因为它是读、加、写三步；这种情况要用 `synchronized` 或 `AtomicInteger`。另外单例的双重检查锁里 `instance` 必须加 `volatile`，否则 `new` 的三步可能被重排，别的线程会拿到还没初始化完的对象。"

## 13. 明天预告（12/01，排期已调整）

明天是 **W5 收官日**，两段各 90 分钟：

1. **反射速通**（90 分钟）：`Class` 三种获取方式、`newInstance`/`getMethod`/`invoke`、自定义注解 + 反射扫描。只求能看懂框架代码，不钻原理。
2. **60 题闭卷总测**（90 分钟）：`study/plans/Java/自检/卷1-JavaSE综合60题.md`，≥48 分通过 → **M2 JavaSE 收官**。

之后 12/02 起进入 W6 JavaWeb，整体顺延 2 天，12 月投递窗口不受影响。

---

## 附：批改与点评（11/30 阅）

### 得分表

| 板块 | 得分 | 满分 | 说明 |
| --- | --- | --- | --- |
| A 判断 | 4.5 | 5 | A5 结论对、理由反了 |
| B 选择 | 4 | 5 | B2 错：CAS 记成了 Lock |
| C 简答 | 5 | 6 | C1 术语、C3 没给出方法名 |
| **合计** | **13.5** | **16** | |

### 逐题批注

**B2（唯一实质性错误）**

题目：`AtomicInteger.incrementAndGet()` 靠什么保证原子性？
你答 **B `Lock`**，正确答案 **C CAS 指令**。

这个错值得重视，因为它是"原子类"安身立命的根本。`AtomicInteger` 之所以叫**无锁**并发工具，正因为内部用的是 `compareAndSet`（CPU 的 `cmpxchg` 指令），不是锁。如果它内部用 `Lock`，那和 `synchronized` 没区别了，"无锁"这个词就白起了。

记忆锚点：**`Atomic*` 的 `*` 是 CAS；`Lock` 的 `*` 是阻塞。**

**A5（结论对，理由反）**

题目："DCL 里 `instance` 不加 `volatile` 也可能正确，所以可以省"。
你判**错**——结论对了；但理由写的是"可以省但风险高"，这就自相矛盾了：如果"可以省"，那这题就该判对。

正确理由：**重排一旦发生就是 NPE，属于"概率低但后果重"，工程上必须加，没有"可以省"这一说**。判断"能不能省"不看概率，看后果是否可接受。

**A3 写得好**："只锁桶头"四个字，说明你真看了 JDK8 的实现逻辑，不是背结论。

**C1 术语错一个**："排序性"应为"**有序性**"（或者说"禁止指令重排序"）。面试时说"排序性"，面试官会以为你在讲排序算法。

**C3 偏薄**：你答"应该用本就是复合的方法"——方向对，但**没给方法名**。面试到这里必须接住："`merge`、`computeIfAbsent`、`compute`、`putIfAbsent`"。答"复合方法"等于让面试官替你说完。

**动手 A 的记录很有意思**：三次结果 `false / true / false` ——**只有一次死循环**。这恰好证明了那个观点："我去掉 `volatile` 也没出错"不能作为"可以不加"的证据。你亲手测出了 1/3 的复现率，这比任何解释都有说服力。

### 整体评价

13.5/16，比前两天（14.5、16）回落。回落的点不在概念，在两个"**精确性**"上：

- 知道 `AtomicInteger` 无锁，但说不出**靠什么**无锁（CAS）
- 知道要用"复合方法"，但说不出**是哪几个**

这和你本周反复出现的"知道但没答全"是同一条线。**明天总测如果有这类题，就按"方法名/CAS/有序性"这种颗粒度要求自己。**

明天就是 M2 收官，这一周的内容会在 60 题里全部过一遍，正好检验这条线补上没有。

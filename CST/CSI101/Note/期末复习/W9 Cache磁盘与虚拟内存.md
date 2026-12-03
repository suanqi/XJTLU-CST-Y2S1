---
title: W9 Cache磁盘与虚拟内存
tags: [CSI101, 期末, W9]
course: CSI101 Computer Systems
---

# W9 · Cache、磁盘与虚拟内存
# Cache, Disk and Virtual Memory

> 讲义：CSI101-L09 ｜ 返回：[[00 期末复习总览]]

---

## 1. 缓存 Cache ⭐

### 1.1 目的与原理
- **目的**：把一部分数据放在**离 CPU 更近**的地方以加速访问；缓存远小于主存，但访问时间只是主存的零头。
- **按内容访问**：主存按**地址**访问；缓存按**内容**访问，故称 **content addressable memory（内容可寻址存储器）**。

### 1.2 局部性原理 Localisation of Memory Access（缓存能工作的根本）
| 局部性 | 含义 | 例子 |
|---|---|---|
| **时间局部性 Temporal** | 最近用过的数据很快会**再次**被用 | 循环、重复调用 |
| **空间局部性 Spatial** | 刚用过的数据**附近**的数据很快被用 | 数组、顺序代码（`add esi, 4` 逐个访问数组） |

**局部性的三个来源**（Lecture 9 p9 原话）：
1. 程序员把相关数据聚成**数组/记录**（clustering related data items in arrays or records）；
2. 程序的**重复模式，即循环**（repeating patterns in a program, i.e. loops）；
3. 编译器对代码的**优化排布**（compiler attempting to organise the code efficiently）。
- 💡 **局部性是程序的性质，不是硬件的性质**——cache 只是"利用"它。

**⚠️ 局部性差时缓存会真正"帮倒忙"**（Lecture 9 p16：*caching can actually cause performance degradation rather than performance improvement*）：
- 例：`myarray[0]`、`myarray[100000]`、`myarray[200000]` 大步跳跃访问大数组（对比顺序访问 `[0]`、`[1]`、`[2]`）。
- **两个成本（延伸推导，讲义只说"会退化"未展开）**：
  1. **搬整块只用一字**：每次 miss 都要从主存搬一整块进缓存，结果只用到其中一个字——带宽和时间白付；
  2. **误踢热块**：装新块必须踢掉旧块，被踢的块可能马上又要用——反而害了后续访问。

### 1.3 缓存块的字段 Fields（Lecture 9 原词）⭐
> 讲义原话：访问缓存的"内容"是主存地址位的**一个子集，称为字段 field**；*a tag field distinguishes one cached memory block from another; a valid bit indicates whether the cache block is being used; an offset field points to the desired data in the block.*

- **index 索引（= 查哪一个缓存块）**：确定这个地址该去查**哪一个缓存块**。Lecture 9 用直接映射公式给出：**index = X mod N**（主存块 X → 缓存块 Y = X mod N）。⚠️ 讲义没有直接写 "index" 这个词，它就是公式算出来的**缓存块号 Y**。
- **tag 标签字段**：**多个主存块会映射到同一个缓存块**（7、17、27、37… 都进块 7），所以缓存块里要存一个 tag，用来**区分"现在装的是哪一个主存块"**。
- **valid bit 有效位**：表示该缓存块**是否正在被使用**（indicates whether the cache block is being used）——刚上电时缓存内容是垃圾，valid=0 表示不可信，块被装入后才置 1。
- **offset 偏移字段**：指向**块内**要取的那一个数据（points to the desired data in the block）。

**一次访问的流程**：
1. 用地址算出 **index**（X mod N）→ 找到缓存块；
2. 查 **valid bit**：=0 → miss（块无效）；
3. 比对 **tag**：与地址里的 tag 一致 → **hit**；不一致 → **miss**（把主存块换进来并更新 tag）；
4. hit 后按 **offset** 从块内取数据。

**地址拆分（标准写法，与讲义公式互补）**：`主存地址 = tag | index | offset`
> 例：8 位地址、缓存 4 块（index 2 位）、每块 4 字节（offset 2 位）→ tag = 8−2−2 = 4 位。
> 地址 `1011 0110₂` → tag=`1011`、index=`01`（查缓存块 1）、offset=`10`（块内第 2 字节）。
> 若块 1 里存的 tag = `1011` → hit；否则 miss。

### 1.4 直接映射 Direct mapped cache（必考计算）
- N 个缓存块时，内存块 X 映射到缓存块 **Y = X mod N**。
> 例：10 块缓存，缓存块 7 只能装内存块 7、17、27、37…（相距 N 的块共享一块，会发生替换）。
> 再例：16 块缓存，内存块 50 → 50 mod 16 = **2**。

### 1.5 替换策略 Replacement policy
| 策略 | 做法 | 特点 |
|---|---|---|
| Optimal（最优） | 淘汰**未来最久不被使用**的块 | 需预知未来 → 只能当**基准 benchmark** |
| **LRU**（最近最少使用） | 淘汰**最久没被访问**的块 | 效果好但复杂（维护访问历史，拖慢缓存） |
| **FIFO**（先进先出） | 淘汰**在缓存里待得最久**的块 | 简单常用 |
| Random（随机） | 随机替换 | 可能误伤常用块，但**永不 thrash（抖动）** |

### 1.6 写策略 Write policy
- **Write-through（写直达）**：每次写**同时更新缓存和主存**（简单，但每次写都访问主存）；
- **Write-back（写回）**：更新暂缓，**脏块 dirty block 被替换时**才写回（快，需要 dirty 位）。

### 1.7 结构与三种架构层面分类（Lecture 9 p21 / p24）
**① Unified vs Harvard（指令与数据是否分开缓存）**
| | Unified（integrated） | Harvard cache |
|---|---|---|
| 结构 | 指令 + 数据**共用一个 cache** | 指令、数据**各自独立 cache** |
| 优点 | 容量利用率高（谁需要谁用） | **各自优化局部性**（讲义原话：provides better locality） |
| 缺点 | 指令与数据**互相挤占** | 电路更复杂（讲义原话：at the cost of greater complexity） |

**② Inclusive vs Exclusive（多级缓存之间的包含关系）**
- **Strictly inclusive（严格包含）**：小缓存（L1）里有的数据，**下一级（L2）一定也有**；
  - L1 逐出块时**不需要传回 L2**（L2 本来就有）→ 省的是**"传输"**；
- **Exclusive（互斥）**：数据**只允许一份拷贝**（在 L1 或 L2，不同时两边都有）；
  - **总可用容量更大**；但 L1 逐出块时**必须搬进 L2** → 有传输开销。
- 讲义原话：两者的权衡 = **访问时间、存储容量、电路复杂度**（access time, memory size, circuit complexity）。

> ⚠️ **易错延伸（讲义未明说）**：inclusive 省的是"**传输**"，**不是"写回"**！
> L1 逐出一个**脏块（dirty）**时，L2 里那份是**旧值**，修改仍必须写回 L2。
> **写回与否由写策略（write through / write back）决定，与包含关系是两件正交的事。**

**③ 多级缓存**：L1（8–64 KB，处理器上，~4 ns）→ L2（64 KB–2 MB，主板/处理器上，15–20 ns）→ … → RAM。

## 2. 磁盘 Disk ⭐

### 2.1 特性与种类
- **非易失**（断电保留）；种类：HDD、SSD、光盘、U 盘。

### 2.2 HDD 结构
- 多个**盘片 platters**（两面记录）；每面 **500–2000 条磁道 tracks**；每磁道 **32–128 个扇区 sectors**；
- **扇区 sector = 最小读写单位**；相同位置的磁道组成**柱面 cylinder**。

### 2.3 寻址方式
- **CHS**（Cylinder-Head-Sector，柱面-磁头-扇区）；
- **LBA**（Logical Block Addressing，扇区绝对编号）——CHS 可映射到 LBA。

### 2.4 读写四步与访问时间公式（必考计算）
**四步**：确定地址 → **寻道 seek**（磁臂移到目标磁道）→ **旋转延迟 rotational latency**（等扇区转到磁头下）→ **传输 transfer**（读写扇区）。

$$\text{Access time} = \text{queue} + \text{seek} + \text{rotational} + \text{transfer} + \text{overhead}$$

> **例题（讲义原题）**：磁盘空闲（queue=0）、overhead=2 ms、平均寻道 12 ms、7200 RPM、传输 8 KB、传输率 4 MB/s。
> - 平均旋转延迟 = 半圈时间 = $\dfrac{0.5}{7200/60}=0.5/120\,\mathrm{s}=4.17\,\mathrm{ms}$
> - 传输时间 = $8\,\mathrm{KB}\ /\ 4\,\mathrm{MB/s}=2\,\mathrm{ms}$
> - 总时间 = 12 + 4.17 + 2 + 2 = **20.17 ms ≈ 20.2 ms**

### 2.5 SSD 对比 HDD
| | HDD | SSD |
|---|---|---|
| 介质 | 磁盘+磁头（机械） | **NAND Flash**（无机械部件） |
| 随机读延迟 | 5–10 ms | **0.1 ms** |
| 吞吐 | 80–100 MB/s | **~500 MB/s** |
| 每 GB 成本 | 便宜 | 贵 **4–6 倍** |

### 2.6 磁盘缓存 Disk cache
- 用一部分主存做缓冲区：写操作**聚批**执行；刚写的数据可能马上被读（从缓存取快得多）。（Java `flush()` = 强制写回。）

### 2.7 读与写
- **Reading** = 把文件从磁盘装入 RAM（加载程序、打开文件）；
- **Writing** = 把 RAM 数据复制到外存。

## 3. 虚拟内存 Virtual Memory ⭐

- 思想与缓存**相反**：**用低层存储器（硬盘）"扩充"高层存储器（主存）**——把数据溢写到磁盘，相当于扩展了主存；
- 磁盘上保留的区域叫 **swap area（交换区）**；
- 例：物理内存 4 GB，虚拟内存上限 8 GB；
- 权衡：**灵活性提升，但比直接访问 RAM 慢**。

### 3.1 辨析：Disk cache vs Swap area（方向相反）⭐

|              | **Disk cache 磁盘缓存**（讲义 p42） | **Swap area 交换区**（讲义 p44） |
| ------------ | --------------------------- | ------------------------- |
| 在哪 Where     | **主存**里划出的一块                | **磁盘**上划出的一块              |
| 给谁用 For what | 给**磁盘**当缓冲区（写操作聚批、刚写的数据缓读）  | 给**主存**当扩充（把程序/数据溢写到磁盘）   |
| 谁管理 Manager  | OS/软件（讲义未明说，延伸）             | OS 换页（讲义未明说，延伸）           |
| 方向 Direction | **向下缓存**：把慢磁盘的数据缓进快主存       | **向上扩充**：把主存放不下的溢到磁盘      |

- **共同点**：都是"一块空间被挪作他用"；
- **区别**：一个**往下**缓存（用快补慢），一个**往上**扩充（用慢补快）——讲义 p44 原话：*virtual memory is, in a sense, **opposite to caching***。
- ⚠️ "谁管理"一行讲义没有明说（p42 只提到 Java `flush()` 暗示软件参与），属延伸补充。

## 4. 云存储 Cloud Storage（了解）

- 数据存在不属于你的数据中心（网络访问）；背后是海量磁盘阵列、**多副本**；
- 每 GB 最便宜、延迟高不稳定 → 用缓存和 CDN 改善；适合备份、归档、大数据、静态内容。

---

## ✅ 自测题

1. 时间局部性与空间局部性各举一个代码例子；什么情况下缓存反而降低性能？
2. 缓存块四字段（tag/index/offset/valid bit）各自作用？查找流程四步？直接映射 Y = X mod N：10 块时块 27 → 哪块？16 块时块 50 → 哪块？
3. 四种替换策略的做法与特点（哪个是基准？哪个永不抖动？）？
4. write-through 与 write-back 的区别（dirty block 是什么）？
5. HDD 读写四步？扇区/磁道/柱面的关系？
6. **计算**：queue=0、overhead=1 ms、平均寻道 10 ms、7200 RPM、传输 4 KB @ 4 MB/s → 平均访问时间？
   （答案：旋转 4.17 + 传输 1 + 10 + 1 = 16.17 ms）
7. SSD vs HDD 的介质/延迟/吞吐/成本对比？
8. 虚拟内存的思想、swap area、优缺点？Disk cache 与 swap area 的"方向相反"对比（位置/作用/方向）？

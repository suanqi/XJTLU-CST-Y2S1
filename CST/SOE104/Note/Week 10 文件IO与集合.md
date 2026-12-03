---
tags: [SOE104, 课程笔记]
week: 10
---

# Week 10 文件IO与集合

> 本周内容：File I/O（文件输入/输出）、List（ArrayList / LinkedList）、Set 与 Map。

## 一、本讲概览

- 上周回顾：
  - OOP 三大原则：封装（encapsulation）、继承（inheritance）、多态（polymorphism）
  - 异常的抛出与处理/捕获（throwing and handling/catching exception）
- 本周学习内容：
  - **File I/O**：学习 Java 文件读写机制，向文件写入数据、从文件读取数据
  - **List**：创建、访问和操作 List（ArrayList 与 LinkedList）；在方法和类（实例变量）中使用 List
  - **Set 和 Map**：特性与支持的操作；用 Set 和 Map 解决问题

---

## 二、Part 1: File I/O（文件输入/输出）

### 2.1 为什么需要文件

- 存储在**变量**中的数据在程序终止后会丢失
- 需要把数据保存到**文件**中；文件存储在目录（directory）里，目录位于存储设备上

### 2.2 文件名的两种写法

- **绝对文件名（absolute file name）**：依赖操作系统，例如 Windows 下：
  - `D:\Teaching\SOE104\AY2627\Slides\Week 10\CPT111_2526_Lecture_10 full.pptx`
- **相对文件名（relative file name）**：相对于当前工作目录（current working directory）：
  - `Slides\Week 10\CPT111_2526_Lecture_10 full.pptx`

### 2.3 File 类与 File 对象

- 在 Java 中用 **File 对象**来表示一个文件：

```java
File file = new File("D:\\Teaching\\SOE104\\AY2627\\Slides\\Week 10\\CPT111_2526_Lecture_10 full.pptx");
```

- **注意**：Java 字符串里反斜杠 `\` 需要转义，所以写成 `\\`
- 由于操作系统可能不同，**不要使用绝对文件名**创建 File 对象；在 Java 中使用**相对文件名**（用正斜杠 `/`）：

```java
File file = new File("data/text1.txt");
```

- **重要**：创建 File 对象**并不会**在电脑上真正创建文件！它只是代表（指向）这个路径。

### 2.4 File 类的常用方法

用于获取文件/目录的属性：

```java
File file = new File("data/text1.txt");
file.exists();          // 文件是否存在
file.isFile();          // 是否是文件
file.isDirectory();     // 是否是目录
file.isHidden();        // 是否隐藏
file.length();          // 文件大小（单位：bytes）
file.canRead();         // 是否可读
file.canWrite();        // 是否可写
file.getAbsolutePath(); // 获取绝对路径
```

用于重命名和删除文件/目录：

```java
file.delete();       // 删除
file.renameTo(f);    // 重命名
file.mkdir();        // 创建目录
```

- **注意**：要真正读写文件内容，需要另一个类（如 PrintWriter / Scanner），仅靠 File 类做不到。

### 2.5 用 PrintWriter 创建新文件

- **PrintWriter** 类用于创建文件并向文本文件写入数据
- 创建前先检查文件是否存在，**避免覆盖已有文件**：

```java
File newFile = new File("data/text2.txt");
if (newFile.exists()) {                  // 先检查是否存在，防止覆盖
    System.out.println("File already exists!");
    System.exit(0);                      // 若已存在，打印消息并退出程序
}

try {                                    // 否则创建新文件
    PrintWriter output = new PrintWriter(newFile);
} catch (IOException ioe) {              // Java 强制我们必须处理这个异常
    System.out.println(ioe.getMessage());
}
```

- 说明：`new PrintWriter(File)` 可能抛出 `IOException`，Java 是 checked exception，编译器强制处理（try-catch 或 throws）。

### 2.6 用 PrintWriter 向已有文件写入数据

```java
File file = new File("data/text1.txt");   // 假设文件已存在
try {
    PrintWriter output = new PrintWriter(file);
                                           // 写法和 System.out.println 类似
    output.println("Jack");
    output.println("Rose");
    output.println("Ship");
    output.close();                        // 必须调用 close() 把数据写入并关闭文件
} catch (IOException ioe) {
    System.out.println(ioe.getMessage());
}
```

- **`close()` 方法必须调用**，用于真正写出数据并关闭文件
- 要创建 `data/text1.txt`，需要**先创建 data 文件夹**

**In-Class Quiz 2**：如果再次运行上面的程序会发生什么？
- ✅ **no more lines added（不会再增加行）**
- ❌ 3 more lines added
- ❌ there is an error message printed

> 解释：`new PrintWriter(file)` 会**覆盖（清空重写）**文件内容，而不是追加。因此无论运行多少次，文件里始终只有 Jack、Rose、Ship 三行。

### 2.7 用 BufferedWriter 提高写入效率

- **BufferedWriter** 先把字符串存在内存中，再一次性写入文件，效率更高：

```java
try {
    FileWriter file = new FileWriter("data/text1.txt");
    BufferedWriter buffer = new BufferedWriter(file);
    buffer.write("Jack");
    buffer.newLine();          // 写入换行符
    buffer.write("Rose");
    buffer.newLine();
    buffer.flush();            // flush() 强制把缓冲区内容写入文件
    buffer.write("Ship");      // 否则要等缓冲区满或 close() 时才写出
    buffer.newLine();
    buffer.close();
} catch (IOException ioe) {
    System.out.println(ioe.getMessage());
}
```

- **`flush()` 方法**：强制把缓冲区内容写入文件；若不调用，则数据会等到缓冲区满或 `close()` 时才写出
- 注意：这里写的是 `write()`（不带换行），换行用 `newLine()`；而 PrintWriter 用 `println()`

### 2.8 用 Scanner 逐行读取文本文件

```java
File file = new File("data/text1.txt");
try {
    Scanner input = new Scanner(file);
    while (input.hasNextLine()) {      // 还有下一行吗？
        String name = input.nextLine();
        Person person = new Person(name);
        System.out.println(person);
    }
    input.close();
} catch (IOException ioe) {
    System.out.println(ioe.getMessage());
}
```

- `new Scanner(File)` 按**行**读取：`hasNextLine()` 判断是否还有行，`nextLine()` 读一行

### 2.9 用 Scanner 读取 CSV 数据

- CSV = comma-separated values（逗号分隔值）文件
- 读取每行后先用 `split` 拆分出各个字段：

```java
File file = new File("data/teamdata.csv");
try {
    Scanner input = new Scanner(file);
    while (input.hasNextLine()) {
        String line = input.nextLine();              // 逐行提取数据
        String[] values = line.split(",");           // 按逗号拆分
        String name = values[0];
        int age = Integer.parseInt(values[1]);       // 字符串转 int
        Person person = new Person(name, age);
        System.out.println(person);
    }
    input.close();
} catch (IOException ioe) {
    System.out.println(ioe.getMessage());
}
```

- 关键方法：`String.split(",")` 拆分、`Integer.parseInt(...)` 把字符串转成 int

### 2.10 用 BufferedReader 提高读取效率

- **BufferedReader** 一次把文件读入内存，之后逐行访问，效率更高：

```java
File file = new File("data/text1.txt");
try {
    FileReader fileReader = new FileReader(file);
    BufferedReader reader = new BufferedReader(fileReader);
    String line;
    while ((line = reader.readLine()) != null) {   // 读到 null 表示文件结束
        System.out.println(line);                  // 逐行访问所有行
    }
    reader.close();
} catch (IOException ioe) {
    System.out.println(ioe.getMessage());
}
```

- 经典写法：`while ((line = reader.readLine()) != null)` —— 读不到内容（返回 `null`）时循环结束

---

## 三、Part 2: List, ArrayList 和 LinkedList

### 3.1 数组（Array）的不足

- 想创建 Person 对象数组，但**事先不知道要存多少个对象**？
  - 数组声明时必须给出大小！
- 想存**任意数量**的对象？
  - 数组不能任意增长！

### 3.2 Java Collections Framework 与 List

- Java 提供了一套更强大灵活的工具来管理对象集合：**Java Collections Framework（Java 集合框架）**
- 包括 List（本部分）、Set 和 Map
- **List**：包含**有序**的零个或多个对象的集合，**同一个对象可以出现多次**
  - 可以添加、删除元素，List 会**自动增长和收缩**以适应其内容

### 3.3 接口（interface）与实现（implementation）

- Java 区分**类型的规范**（它做什么？）和**实现**（代码是什么？）
- **List、Set、Map 都是接口（interface）**：它们定义了这些类型如何工作，但不提供实现代码
  - List 的实现有：（1）**ArrayList** 或（2）**LinkedList**
- 好处：使用者可以在不同场景选择不同实现

### 3.4 创建 List（钻石操作符 `<>`）

- 创建 List 时，用钻石操作符 `<>` 指定对象/泛型类型：

```java
List<String> list1 = new ArrayList<String>();
List<String> list2 = new LinkedList<String>();
```

- 如果左右两边的泛型类型参数相同，Java 可以**自动推断**，右边可留空（钻石操作符）：

```java
List<String> list1 = new ArrayList<>();   // 空着就行，推荐这样写
List<String> list2 = new LinkedList<>();
```

- ArrayList 和 LinkedList 都是 List 的实现：
  - 两者都提供 List 的全部操作，且操作行为必须符合 List 的文档描述
  - list1 和 list2 行为一致：**无论换成 ArrayList 还是 LinkedList，代码都不会出错**（互换实现不破坏代码）

### 3.5 List 常用操作

```java
List<Integer> list = new ArrayList<>();   // 声明整数 List（用包装类 Integer）
```

| 操作 | 代码 | 说明 |
|---|---|---|
| 添加（加到末尾） | `list.add(5)` | adding to the back of list |
| 插入（指定位置） | `list.add(1, 3)` | 在下标 1 处插入 3 |
| 赋值/替换 | `list.set(2, 7)` | 替换该下标处的值 |
| 获取 | `list.get(2)` | 取下标 2 的元素 |
| 长度 | `list.size()` | 元素个数 |
| 删除 | `list.remove(1)` | 删除下标 1 的元素 |
| 清空 | `list.clear()` | 删除全部元素 |

- 从数组创建 List：

```java
List<Integer> list = new ArrayList<>(Arrays.asList(10, 20, 30));
```

**In-Class Quiz 3**：执行以下操作后结果是什么？

```java
List<String> list = new ArrayList<>();
list.add("A");
list.add("B");
list.add("C");
list.add(1, "X");
list.set(2, "Y");
System.out.println(list);
```

- ✅ `[A, X, Y, C]`
- ❌ `[A, B, X, Y, C]` / `[A, X, B, Y, C]` / `[A, X, B, C, Y]`

> 推导：add 后为 [A, B, C]；`add(1, "X")` 在下标 1 **插入** X → [A, X, B, C]；`set(2, "Y")` 把下标 2（即 B）**替换**为 Y → [A, X, Y, C]。

### 3.6 List 接口 vs ArrayList 类

```java
List<Integer> list = new ArrayList<Integer>();
```

- **List 是接口**：一种不能直接用 `new` 构造的类型，它规定了一个 List 必须提供哪些操作
- **ArrayList 是类**：一个具体类型（concrete type），提供了这些操作的实现
- ArrayList 不是 List 唯一的实现，只是**最常用**的实现；LinkedList 是另一个实现

### 3.7 对象类型 / 泛型类型参数（包装类）

```java
List<Integer> list = new ArrayList<Integer>();
```

- 我们写 `List<Integer>` 而不是 `List<int>`
- **List 只能处理对象类型，不能处理基本类型（primitive types）**
- Java 中每个基本类型（小写、缩写）都有对应的对象类型（大写、全拼）——即**包装类（wrapper class）**，例如：

| 基本类型 | 包装类 |
|---|---|
| int | Integer |
| double | Double |
| char | Character |
| boolean | Boolean |
| long | Long |
| float | Float |
| byte | Byte |
| short | Short |

- 用钻石操作符 `<>` 参数化类型时，Java 要求使用这些对象类型

### 3.8 ArrayList vs LinkedList

List 的两种实现：

| | ArrayList | LinkedList |
|---|---|---|
| 底层数据结构 | 可扩容数组（Resizing Array） | 双向链表（Doubly Linked List） |
| 存储和访问 | 快（Fast） | 慢（Slow） |
| 插入和删除 | 慢（Slow） | 快（Fast） |

> 你以后会在 Data Structure（数据结构）课程里亲手从零实现这两种结构。

### 3.9 用增强 for 循环遍历 List

```java
for (int x : list) {
    System.out.print(x + " ");
}
```

课堂演示示例：
- 写函数 `findMaxInt`：用增强 for 循环找出整数 List 中的最大元素
- 写函数 `readFile`：接收文件名，返回由文件内容生成的 `List<Person>`
- 写 `Team` 类：用 List 存储一组 Person 对象（实例变量）

### 3.10 示例：findMaxInt

```java
public static int findMaxInt(List<Integer> list) {
    int max = list.get(0);
    for (int num : list) {
        if (num > max) {
            max = num;
        }
    }
    return max;
}
```

### 3.11 示例：readFile 读取文件并返回 List\<Person\>

- 文件里每行是一个 Person 的名字：

```java
public static List<Person> readFile(String fileName) {
    File file = new File(fileName);
    List<Person> list = new ArrayList<>();
    try {
        Scanner input = new Scanner(file);
        while (input.hasNextLine()) {
            String name = input.nextLine();
            Person person = new Person(name);
            list.add(person);
        }
        input.close();
    } catch (IOException ioe) {
        System.out.println(ioe.getMessage());
    }
    return list;
}
```

### 3.12 练习：Team 类

- 写一个 Team 类，用 **List** 作为实例变量存储一组 Person 对象
- 要求：完成构造方法（constructors），以及实例方法如 `talk()`——逐个对全队成员说话（one-by-one）
- 要点：类里声明 `private List<Person> members;`，构造器中 `new ArrayList<>()` 初始化，`talk()` 用增强 for 循环遍历

---

## 四、Part 3: Set 和 Map

### 4.1 Set 的特性

- **Set** 存储**无序**的零个或多个**唯一**对象的集合：
  - **没有顺序概念**：一个元素要么在集合里，要么不在
  - **没有重复**：同一个对象不能在 Set 中出现多次
- Java 中两种常用 Set 实现：
  - **HashSet** —— 用哈希表（hash table）实现
  - **TreeSet** —— 用自平衡树（self-balancing tree）数据结构实现
- 其他实现：LinkedHashSet 和 EnumSet（将在 Data Structure 和 Advanced OOP 课程中学习）

### 4.2 Set 常用操作

```java
Set<Integer> set = new HashSet<>();   // 声明整数 Set，用 HashSet 实现
```

| 操作 | 代码 | 说明 |
|---|---|---|
| 添加 | `set.add(5)` | 无顺序概念 |
| 检查成员 | `set.contains(5)` | 在或不在（返回 boolean） |
| 删除 | `set.remove(5)` | |
| **并集（union）** | `set.addAll(c)` | set ∪ c |
| **交集（intersection）** | `set.retainAll(c)` | set ∩ c |
| **差集（difference）** | `set.removeAll(c)` | set \ c |
| **包含/子集判断** | `set.containsAll(c)` | 检查 set ⊇ c |
| 大小 | `set.size()` | |
| 清空 | `set.clear()` | |

> `c` 表示另一个集合（collection），如另一个 Set。

### 4.3 遍历 Set

- 同样可以用增强 for 循环（for-each loop）遍历 Set：

```java
public static void main(String[] args) {
    Set<String> set = new HashSet<>();
    set.add("B");
    set.add("C");
    set.add("A");
    System.out.println(set);
    for (String string : set) {
        System.out.println(string);
    }
}
```

- 注意：HashSet **不保证顺序**，输出顺序可能与插入顺序不同

**In-Class Quiz 4**：检查 "D" 是否在 Set 中会打印什么？

```java
Set<String> set = new HashSet<>();
set.add("B");
set.add("C");
set.add("A");
System.out.println(set.contains("D"));
```

- ✅ **false**
- ❌ null / there is an exception message printed

> `contains` 返回 boolean，元素不存在时返回 `false`，不会抛异常。

### 4.4 Set 操作示例 1：并集、包含判断、交集

```java
public static void main(String[] args) {
    Set<Integer> set1 = new HashSet<>();
    set1.addAll(Arrays.asList(new Integer[] {1, 3}));   // 从数组创建的 List 再创建 Set
    Set<Integer> set2 = new HashSet<>();
    set2.addAll(Arrays.asList(new Integer[] {2, 5, 4}));
    set1.addAll(set2);                                  // 并集
    System.out.println("set1 = set1 ∪ set2 = " + set1);
    System.out.println(set1.containsAll(set2));         // 判断 set1 ⊇ set2

    Set<Integer> intersectionSet = new HashSet<>(set1); // 从一个 Set 拷贝创建另一个 Set
    Set<Integer> set3 = new HashSet<Integer>();
    set3.addAll(Arrays.asList(new Integer[] {1, 5, 6, 7}));
    intersectionSet.retainAll(set3);                    // 交集
    System.out.println("set1 ∩ set3 = " + intersectionSet);
}
```

### 4.5 Set 操作示例 2：差集与删除元素

```java
public static void main(String[] args) {
    Set<Integer> set4 = new HashSet<>();
    set4.addAll(Arrays.asList(new Integer[] {1, 2, 3, 4, 5}));
    Set<Integer> set5 = new HashSet<>();
    set5.addAll(Arrays.asList(new Integer[] {2, 5}));

    Set<Integer> setDifference = new HashSet<>(set4);   // 先拷贝，避免修改原集合
    setDifference.removeAll(set5);                      // 差集
    System.out.println("set4 \\ set5 = " + setDifference);
    setDifference.remove(1);                            // 删除单个元素
    System.out.println(setDifference);
}
```

### 4.6 Map 的特性

- **Map** 存储**键/值对（key/value pairs）**，每个键关联一个值
  - 给定一个键，Map 可以**非常快**地查找到关联的值
- Map 也被称为**字典（dictionary）**或**符号表（symbol table）**
- Map 的实现：**TreeMap、HashMap 和 LinkedHashMap**

### 4.7 Map 常用操作

| 操作   | 代码                         | 说明             |
| ---- | -------------------------- | -------------- |
| 添加映射 | `map.put(key, val)`        | 添加映射 key → val |
| 取值   | `map.get(key)`             | 获取某个键对应的值      |
| 是否含键 | `map.containsKey(key)`     | 测试 Map 是否有该键   |
| 是否含值 | `map.containsValue(value)` | 测试 Map 是否有该值   |
| 删除映射 | `map.remove(key)`          | 删除一个映射         |
| 取所有键 | `map.keySet()`             | 返回包含所有键的 Set   |

**In-Class Quiz 5**：查找 "Minie" 会打印什么？

```java
Person jack = new Person("Jack", 21);
Person rose = new Person("Rose", 18);
Person mickey = new Person("Mickey", 98);
Map<String, Person> team = new HashMap<>();
team.put("Jack", jack);
team.put("Rose", rose);
team.put("Mickey", mickey);
Person guy = team.get("Minie");
System.out.println(guy);
```

- ✅ **null**
- ❌ false / empty string / there is an exception message printed

> `get` 一个不存在的键返回 `null`，打印 `guy` 会输出 `null`。

### 4.8 Map 操作示例与遍历

```java
Map<String, Person> team = new HashMap<>();   // 创建一个空 Map

team.put("Jack", jack);
team.put("Rose", rose);
team.put("Mickey", mickey);
Person person;
person = team.get("Minie");
if (team.containsKey("Jack")) {               // 先判断再取值，避免拿到 null
    person = team.get("Jack");
    // do something with person
}

for (String key : team.keySet()) {            // 遍历 Map 的所有键
    System.out.println(key + ": " + team.get(key));
}
```

- 可以遍历 Map 的键集合（`keySet()`），再用 `get(key)` 取对应值

### 4.9 Map 应用示例：NumWords（词频统计）

- 问题：给定一个含重复单词的字符串列表，如 `["a", "b", "a", "c", "b", "word", "a", "word"]`，找出出现了哪些单词、各出现多少次
- 用 Map 的算法（NumWords）：
  1. 创建一个 `Map<String, Integer>`
  2. 遍历列表中所有字符串
  3. 用每个字符串作为 Map 的键
  4. 用 Integer 值记录该字符串出现的次数
  5. 分两种情况：
     - **第一次**见到该单词：Map 里还没有，**添加**它
     - **之后**再见到：Map 里已有，**更新**它

```java
import java.util.HashMap;
import java.util.Map;

public class NumWords {
    public static Map<String, Integer> wordCount(List<String> list) {
        Map<String, Integer> map = new HashMap<>();
        int num;
        for (String word : list) {
            if (!map.containsKey(word)) {        // 第一次见到 word
                map.put(word, 1);
            }
            else {                               // 已经见过，次数 +1
                num = map.get(word);
                map.put(word, num + 1);
            }
        }
        return map;
    }
}
```

**In-Class Quiz 6**：哪个 Java 集合保留插入顺序且允许重复元素？
- ✅ **List**
- ❌ Set / Map

### 4.10 本讲总结

- 学会了创建、读取和写入文件（File I/O）
- 学会了用 ArrayList 和 LinkedList 创建、访问和操作 List
- 学会了用 Set 和 Map 解决问题

---

## 五、实验部分（Lab Week 10）

### 5.1 实验总览

- 本周继续 Clock 系列编程，但改用 **ArrayList 存储多个 Clock 对象**
  - 提供了**骨架文件（skeleton file）**和 **Clock.java**
- 另外还要用 List 和 Map 解决编程问题

### 5.2 Lab Exercise #10.1：HouseOfClocks 2.0 的 printClocksCollection

- **任务**：补全 `HouseOfClocks` 类的 `printClocksCollection` 方法
- **目标**：打印这个 HouseOfClocks 的时钟集合（clock collection）里的**所有**时钟
  - 每个时钟打印一行，格式为 `"Clock "` 后跟时钟的 `HH:MM` 格式
- **说明**：ArrayList 库已导入，无需导入其他库
- 涉及知识点：ArrayList 存储对象、增强 for 循环遍历、按格式输出
- 关键写法（参考模式）：

```java
// 假设类中已有实例变量 List<Clock> clocks（或 ArrayList<Clock>）
public void printClocksCollection() {
    for (Clock c : clocks) {
        System.out.println("Clock " + c);   // 或按 HH:MM 格式化输出
    }
}
```

- 输出格式要求每行形如 `Clock 12:34`（HH:MM），可借助 Clock 类已有方法/toString 得到小时与分钟

### 5.3 Lab Exercise #10.2：Same First Letter（同首字母分组）

- **任务**：给定一个非空字符串的列表，写一个方法返回 `Map<String, String>`：
  - **键**：每个出现过的不同首字母
  - **值**：所有以该字母开头的字符串按列表中出现的顺序用逗号 `,` 拼接在一起
- **说明**：Arrays、ArrayList、List、Map、HashMap 库已导入
- 测试用例：
  - `sameFirstLetter(["alice", "bob", "apple", "banana"])` → `{"a": "alice,apple", "b": "bob,banana"}`
  - `sameFirstLetter(["after", "all", "this", "time", "always"])` → `{"a": "after,all,always", "t": "this,time"}`
- 关键写法（参考模式）：

```java
public Map<String, String> sameFirstLetter(List<String> list) {
    Map<String, String> map = new HashMap<>();
    for (String s : list) {
        String first = s.substring(0, 1);      // 取首字母
        if (map.containsKey(first)) {
            map.put(first, map.get(first) + "," + s);   // 已有：追加 ",字符串"
        } else {
            map.put(first, s);                 // 第一次：直接放入
        }
    }
    return map;
}
```

- 涉及知识点：Map 的 put/get/containsKey、字符串 `substring`、按顺序拼接

### 5.4 Lab Challenge #10.1：HouseOfClocks 2.0 的 numEarlierClocks

- **任务**：补全 `HouseOfClocks` 类中的 `numEarlierClocks` 方法
- **目标**：返回该 HouseOfClocks 时钟集合中**比给定 Clock 更早**（earlier）的时钟数量
- **说明**：ArrayList 库已导入，无需导入其他库
- 涉及知识点：遍历 ArrayList、对象间比较（时间先后）、计数
- 关键写法（参考模式）：

```java
public int numEarlierClocks(Clock that) {
    int count = 0;
    for (Clock c : clocks) {
        if (c 比 that 早) {   // 比较小时/分钟或时间大小
            count++;
        }
    }
    return count;
}
```

- 比较"更早"通常比较 Clock 的小时（hours）与分钟（minutes），可借助 Clock 类的字段或方法实现

### 5.5 Lab Challenge #10.2：Count Vowel File（统计文件中的元音数）

- **任务**：完成 Java 方法 `int countVowelFile(String filename)`：给定文本文件名，返回文件中**元音字母（vowels）的数量**
- **说明**：系统已设置导入 `import java.io.*;` 和 `import java.util.*;`
- 测试用例：`countVowelFile("TestFile1.txt")` → 4
- 涉及知识点：文件读取（Scanner/BufferedReader）、逐字符判断、计数
- 关键写法（参考模式）：

```java
public int countVowelFile(String filename) {
    int count = 0;
    try {
        Scanner input = new Scanner(new File(filename));
        while (input.hasNextLine()) {
            String line = input.nextLine().toLowerCase();  // 统一小写，避免遗漏大写
            for (char ch : line.toCharArray()) {
                if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {
                    count++;
                }
            }
        }
        input.close();
    } catch (IOException ioe) {
        System.out.println(ioe.getMessage());
    }
    return count;
}
```

- 元音为 a、e、i、o、u（通常含大写时需先转小写或同时判断大小写）
- 其余时间提示：如果提前完成，可继续做其他在线练习或 CW1

---

## 六、练习/考试要点

### 6.1 文件 I/O 考点与易错点

1. **PrintWriter 是覆盖写，不是追加写**：对同一文件再次 `new PrintWriter(file)` 会清空原内容重写，重复运行不会多出行（Quiz 2 答案）
2. **`close()` 必须调用**：不调用可能导致数据没写入/文件未关闭；BufferedWriter 还需 **`flush()`** 才能立即把缓冲区内容写入文件（否则要等缓冲区满或 close）
3. **`new File(...)` 不真正创建文件**：它只代表路径；真正创建文件靠 PrintWriter 等类
4. **相对路径与正斜杠**：考试写 `new File("data/text1.txt")` 而不是 Windows 绝对路径 `D:\...`；路径中含反斜杠时字符串里要写 `\\`
5. **先建文件夹再写文件**：要写入 `data/text1.txt`，需先存在 `data` 目录
6. **`PrintWriter`/文件操作必须处理 `IOException`**（checked exception）：try-catch 或 throws
7. **读取的两种套路**：
   - Scanner：`while (input.hasNextLine()) { input.nextLine(); }`
   - BufferedReader：`while ((line = reader.readLine()) != null) { ... }`
8. **CSV 解析套路**：`line.split(",")` → `values[0]` 字符串、`Integer.parseInt(values[1])` 转数字

### 6.2 List 考点与易错点

9. **List 保留插入顺序且允许重复**；Set 无序且无重复；Map 存键值对（Quiz 6 答案：List）
10. **接口 vs 实现**：`List` 是接口（不能 `new`），`ArrayList`/`LinkedList` 是具体实现类；互换实现代码不破坏
11. **钻石操作符**：右边可省略类型 `new ArrayList<>()`；泛型只能放**包装类**（`List<Integer>` 而非 `List<int>`）
12. **`add(e)` 是追加到末尾，`add(index, e)` 是插入**（原位置及之后元素后移）；**`set(index, e)` 是替换**（不改变长度）；`get/size/remove/clear` 注意索引从 0 开始（Quiz 3 推导：[A, X, Y, C]）
13. **ArrayList vs LinkedList 效率**：ArrayList 存储访问快、插入删除慢；LinkedList 反之
14. 遍历 List 用增强 for 循环：`for (int x : list)`
15. 常见题型：写 `findMaxInt`（求最大）、`readFile`（读文件返回 List\<Person\>）、类中用 List 作实例变量（如 Team 类 + talk() 方法）

### 6.3 Set / Map 考点与易错点

16. **Set 集合运算对应关系**（易混，务必记牢）：
    - `addAll(c)` → 并集 set ∪ c
    - `retainAll(c)` → 交集 set ∩ c
    - `removeAll(c)` → 差集 set \ c
    - `containsAll(c)` → 判断 set ⊇ c（是否包含另一集合）
17. **`contains` 返回 boolean**：不存在返回 `false`，不抛异常（Quiz 4 答案）
18. **`map.get(不存在的键)` 返回 `null`**（Quiz 5 答案：打印 null）；避免出错可先 `containsKey(key)` 再 get
19. **Map 遍历套路**：`for (String key : map.keySet()) { map.get(key); }`
20. **词频统计（NumWords）模式**是经典考题：`containsKey` 判断第一次（put 1）还是后续（get 后 +1）
21. **HashSet/HashMap 无序**：不要假设输出顺序等于插入顺序；Map 常用实现有 TreeMap、HashMap、LinkedHashMap

### 6.4 实验题型套路（Lab Week 10）

22. **printClocksCollection / numEarlierClocks**：ArrayList 存对象 + 增强 for 遍历；按要求格式化输出（"Clock HH:MM"）、比较时间先后并计数
23. **sameFirstLetter**：Map 分组套路——`substring(0, 1)` 取首字母作键；首次 put 原字符串，之后 `put(key, 旧值 + "," + 新字符串)`（注意值的拼接顺序）
24. **countVowelFile**：Scanner 逐行读文件 → `toLowerCase()`（防漏大写元音）→ 逐字符判断 `a/e/i/o/u` → 计数返回

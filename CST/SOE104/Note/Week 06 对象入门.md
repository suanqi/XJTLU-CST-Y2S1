---
tags: [SOE104, 课程笔记]
week: 06
---

# Week 06 对象入门（Introduction to Objects）

## 一、上周回顾与本周概览

**上周（Week 05）已学：**
- 数组与循环（Arrays and Loops）：用数组存储有用信息（基本类型和对象）、用循环遍历数组
- 方法（Methods）：把代码拆分成块（blocks）、使用 `public static` 方法、让 main 方法更小

**本周内容：**
- 对象（Objects）：把世界表示为对象
- 构造器（Constructor）：填充（populate）实例变量
- public 与 private：变量和方法应该共享还是私有？
- 封装（Encapsulation）：数据隐藏（data hiding）
- 在数组中使用对象 + for 循环
- static 与非 static
- 比较两个对象

## 二、原始类型没有方法（Primitives don't have methods）

- 基本数据类型（int、double、boolean 等）存储一个**实际的值**——变量本身就持有该值
- 基本类型**没有方法**，只有值

## 三、包装类（Wrapper Classes）

- 之前介绍过「包装类」（Wrapper Classes），例如：

```java
Integer.parseInt("3");
```

- 包装类用于在 String、Integer 等之间转换，是把基本类型当作对象来用的一种方式：把基本类型「包」起来以访问有用的方法
- 虽然 `int` 是基本类型，但 `Integer` 允许把它当对象处理，从而可以使用 `compare()`、`toString()` 等大量方法

## 四、对象有方法（Objects have methods）

- 对象（String、Scanner、Math）通过**引用（reference）**被引用——变量持有的是指向对象的内存地址
- 对象包含**属性**（变量，properties）和**行为**（方法，behaviour）

## 五、对象（Objects）

- Java 是面向对象语言：Java 中几乎一切都是对象
- 世界也是面向对象的：现实世界中的几乎一切都是对象
- 现实世界的对象具有**状态（state）**和**行为（behaviour）**

**示例**：游戏中的一个角色（character）可以有
- 状态：位置（Location）、分数（Points）、力量（Strength）、武器（Weapons）——状态可以改变
- 行为：走路（Walk）、战斗（Fight）——行为会改变状态

**对象要点：**
- 对象可以存储我们需要的一切
- 对象有属性（Attributes）——即变量
- 对象有方法（Methods）
- 任何东西都可以是对象
- 最好把相关联的数据组合在一起作为一个对象

## 六、已经用过的 Java 对象：String 与 Scanner

### String 对象

```java
public class UsingStrings {
    public static void main(String[] args) {
        String someText;
        someText = new String();
        someText = "Hello Brennan";
        System.out.println(someText);
    }
}
```

- 变量 `someText` 声明后持有 String 类的一个对象
- `new String()` 创建（即**实例化**）一个新的 String 对象
- 该对象被赋值为 `"Hello Brennan"`

### String 常用方法

```java
myString.length();
myString.toLowerCase();
myString.toUpperCase();
myString.equals(anotherString);
myString.equalsIgnoreCase(anotherString);
myString.contains("java");
```

### Scanner 对象（回顾）

- Scanner 对象用于接收 System 输入字符流，即访问你键入的字符
- 与 String 一样，Scanner 也是对象，包含大量有用的方法
- 其目的是接收并处理键盘输入

### 对象小结

- 对象可以有方法
- 可以存储数据
- 有很多现成（pre-written）的对象：别人写的代码，存放在 Java 库（library）中，可按需 import，可以直接访问它们的方法
- 你也可以创建自己的对象！

## 七、数据对象（Data Objects）——创建自己的对象

- Java 中最常见的对象类型之一是**数据对象**（data object）
- 通常代表一个真实世界的对象，比如 Person：
  - 它并不代表一个完整的人
  - 它只保存我们关心的那些数据片段
- 我们可以写一个 Java **类（class）**来表示这个对象

### Java 中的类

- 目前为止我们一直在单一类中工作：一切都是 static 的，即「静态类」
  - static 意味着类只是类——运行时只有它的一个版本
- 然而，我们可以用同一个类创建多个对象

## 八、Person 类

- 若要存储关于人的信息，可以创建 Person 对象
- 每个 Person 有多个不同的属性：姓名（Name）、性别（Gender）、城市（City）、出生日期（Date of birth）、ID 号（ID number）
- 类定义了每个 Person 对象将持有的数据
- 会有很多 Person 对象（每个人一个），每个 Person 对象包含不同的数据
- 每个 Person 对象都是 Person 类的**一个实例（instance）**，这些变量叫做**实例变量（instance variables）**
- 声明方式与之前创建的类文件类似：`public class Person { ... }`，最好放在一个新的 Java 文件中

### 实例变量要点

- 每个 Person 都不同，因此会存储不同的值
- 注意：实例变量**不是 static**！如果它们是 static，那么无论创建多少个对象，都会互相覆盖（overwrite）
- 每个 Person 对象包含不同的数据；每个对象都是类的一个实例；这些变量称为实例变量

**目前我们的类（还没有方法、没有 main）：**

```java
public class Person {
    String name;
    String gender;
    String city;
    String dateOfBirth;
    int idNumber;
}
```

- 没有方法、没有 main 方法——那么如何给每个对象赋值呢？答案：构造器。

## 九、构造器（Constructors）——创建互不相同的对象

- 对象有一种特殊的方法叫「构造器」（Constructor）
- 用于在对象被创建（「构造」）时赋值
- 也可以执行任何初始任务
- 可以有参数——想要什么参数都行；参数可用来给实例变量赋值
- 对象创建时会寻找构造器；每次创建新对象时都会运行该方法——这就是把变量传入对象的方式
- 一个类可以有**多个构造器**，但至少应有一个

**构造器的规则：**
- 构造器名**与类名完全相同**——它是唯一以大写字母开头的方法
- 构造器**没有返回类型**（no return type）
- 构造器应为对象的每个数据字段（实例变量）各取一个参数（并非必须，但本例中应该如此）
- 这些参数是**局部变量（local variables）**，需要把它们赋给实际的实例变量，如下：

```java
public class Person {
    String name;
    String gender;
    String city;
    String dateOfBirth;
    int idNumber;

    // Constructor
    public Person(String name, String gender,
            String city, String dOB, int id){
        this.name = name;
        this.gender = gender;
        this.city = city;
        this.dateOfBirth = dOB;
        this.idNumber = id;
    }
}
```

- 注意：Person 类**没有 main 方法**，main 会放在一个单独的「控制器类」（controller class）中

## 十、this 引用（This Reference）

构造器里出现了两个同名变量，容易混淆：
- 一个是**实例变量**，在整个类中都能看到
- 一个是在构造器函数内创建的**局部变量**，保存传入的参数，只在构造器内存在

```java
public Person(String name) {
    this.name = name;
}
```

**两种解决办法：**

方法一：使用不同的变量名：

```java
public Person(String inputName) {
    name = inputName;
}
```

方法二：使用 `this.name`（`this` 关键字）：

```java
public Person(String name) {
    this.name = name;
}
```

- 使用 `this.` 时，引用的是**实例变量**：`this.name` 是类变量，`name` 是局部变量
- `this.____` 指代「当前这个特定的对象」：
  - 可以引用它自己的变量和方法
  - 可以在类内部调用它自己的任何方法或变量
  - 在构造器中非常有用

```java
this.name = "A call to the object";
this.getName();
```

## 十一、创建 Person 对象（从 Main 类中创建）

- `main()` **不在** Person 类中
- 在 main 方法中创建新的 Person 对象——就像之前创建 `new Scanner` 等对象一样
- 传入的参数要与构造器匹配：

```java
public static void main(String[] args) {
    Person p1 = new Person("James Bond", "M",
    "London", "1921-11-11", 007);
}
```

用同一个类创建多个不同的人：

```java
public static void main(String[] args) {
   Person p1 = new Person("James Bond", "M",
   "London", "1921-11-11", 007);

   Person p2 = new Person("Jackie Chan", "M",
   "Hong Kong", "1954-4-7", 1);
}
```

直接通过数据字段访问数据（此时还未封装）：

```java
System.out.println(p1.name);
System.out.println(p2.name);
```

**现在有了两个不同的类：**

| 主类（controller class） | Person 类（data class） |
| --- | --- |
| 包含 main() 方法 | 不是 static 的 |
| 通常是 static 的 | 定义 Person 数据对象：数据字段和方法 |
| 整个应用中只有一个主类 | 有构造器，用于构造数据不同的 Person 数据对象 |
| 没有构造器 | 会存在很多不同的 Person 数据对象 |
| 可以持有大量对象（如 Person 数据对象） | 每个 Person 对象保存一个人的数据 |

- 到目前为止，Person 类定义的是一个很基础的数据对象（其实更像结构体 struct——还没有方法）
- **问题**：现在任何人都可以直接访问数据字段，也**可以修改**它们——我们不希望这样！

## 十二、public 与 private（数据隐藏）

- 到目前为止我们不太在意；在**同一个类内部**，public 和 private 都能工作（可以创建 `public void` 或 `private void` 方法）
- 但涉及**多个类**时，两者就有区别了：
  - **private**：只能被**该类自己**访问——适合内部方法，即只需要在对象内部完成的事情
  - **public**：可以被**其他类**访问——适合需要被外部访问的对象方法
- 好习惯：出于数据安全，**默认应该用 private**；变量、方法都应是 private，除非需要从其他类访问
- 构造器和需要被外部调用的方法**应该是 public**！

## 十三、封装（Encapsulation）

- 所有属性都应是 private；内部运作也应是 private——对象只共享它需要共享的东西
- 可以用 **getter 方法**访问部分私有属性：

```java
private String name;

public String getName() {
    return name;
}
```

- 私有实例变量和私有方法只能在同一类内部访问——但这样就没有人能读到数据对象的数据了
- 解决：添加**访问器方法（accessor methods），即 'getters'**——用于返回私有数据的 public 方法
- 把数据以及类/对象的内部运作隐藏起来，只通过 public 方法访问，就叫做**封装（encapsulation）**
- 封装是 OOP 和 Java 的**核心原则之一**

回到主类，用 getter 方法访问数据（此时**无法修改**数据）：

```java
public static void main(String[] args) {
   Person p1 = new Person("James Bond", "M",
   "London", "1921-11-11", 007);

   Person p2 = new Person("Jackie Chan", "M",
   "Hong Kong", "1954-4-7", 1);

   System.out.println(p1.getName());
   System.out.println(p2.getName());
}
```

**一点历史（setters 与不可变对象）：**
- 以前还会写 'setter'，现在仍然常见
- 但如今的趋势是**不可变对象（immutable objects）**：对象创建后不可修改；要改数据就必须新建对象
- 原因：并行/并发处理（parallel/concurrent processing）如今更加普遍，不可变对象对此更安全
- （setter 的另一个好处：可以在设置值之前加入合法性检查）

## 十四、static 与非 static

- `static` 意味着整个类**只有一个实例**：即使创建 100 个对象，如果用 static 变量存人名，那么每个人都同名
- 如果是 static，每个新对象都会**覆盖**之前的变量（有时也有用）

**对比示例**（同样调用 `p1.getName()` / `p2.getName()`）：

```java
public class Person {
    private static String name;   // static：第二个对象覆盖第一个
    private String gender;
    private String city;
    private String dateOfBirth;
    private int idNumber;
}
```

- name 是 static 时：第二次构造把第一次覆盖掉，两个对象都输出 Jackie Chan

```java
public class Person {
    private String name;          // 非 static：各自独立
    private String gender;
    private String city;
    private String dateOfBirth;
    private int idNumber;
}
```

- 非 static 时：两个 name 存为独立的实例变量，互不相同

**static 的使用场合：**
- 我们的 main 方法是 static 的，因为整个程序只有一个 main
- 前几周的方法都是 static，因为当时只用单个类、没有对象；变量同理
- 但处理 Person 这类对象时，**不用 static**
- static 的好用法：想统计创建了多少个对象（比如多少个 Person 对象）——用 static 变量来计数

## 十五、基本类型变量 vs 对象变量，== 与 .equals()

### 变量传递的是值还是引用

- `int`、`double` 是持有基本数据的变量；`String` 是指向对象（String）的变量
- 区别：
  - 基本类型变量**持有值**
  - 对象变量**持有引用**——指向对象内存地址的指针

```java
int myNumber = 7;
int newNumber = myNumber;
myNumber ++;
```

- 这里 myNumber 的值（7）被赋给 newNumber，之后两个变量**完全无关**

### 对象 vs 基本类型（打印数组）

```java
Person[] people = new Person[2];
people[0] = p1;
people[1] = p2;
System.out.println("Array is " + people);
```

- 数组不是基本类型；不循环遍历而直接打印整个数组，会输出**引用**：

```
Array is [Lecture6.Person;@15db9742
```

### 对象变量是指针（pointers）

```java
Person person1 = new Person("Bill");
Person person2 = new Person("Ben");
```

- person1 → `0x3A28214C`（Person, Name = Bill）；person2 → `0x3A282152`（Person, Name = Ben）
- 对象变量持有对象在内存中的**地址**；它与对象本身完全分离，不知道也不持有对象的任何值；它们「指向」内存中的地址——在有些语言中就叫**指针（pointers）**

### 按引用传递（Pass by reference）

```java
person2 = person1;
```

- 内存地址（引用）从 person1 **复制**给 person2，**没有任何值被复制**
- 此后 person1 和 person2 **指向同一个 Person 对象**

```java
Person person1 = new Person("Bill");
Person person2 = new Person("Ben");
person2 = person1;
person1.setName("David");
System.out.println("Name is " + person2.getName());
```

**输出：`Name is David`**（因为两个变量指向同一对象）

### == 与 .equals()

- 基本类型变量持有值，`==` 比较值，相同则返回 TRUE：

```java
double number1 = 3.214;
double number2 = 3.214;   // number1 == number2 → true
```

- 对象变量持有地址，`==` 比较**地址**，相同则返回 TRUE（可以说是在比较地址的值）：

```java
Person p1 = new Person("John");
Person p2 = p1;           // p1 == p2 → true（同一个地址）
```

- 若值相同但地址不同（两个独立对象、数据恰好一样），`==` 返回 false：

```java
Person p1 = new Person("James Bond", "M", "London", "1921-11-11", 007);
Person p2 = new Person("James Bond", "M", "London", "1921-11-11", 007);

System.out.println(p1 == p2);   // → false
```

### .equals() 方法

- Java 中对象都有 `.equals()` 方法，例如 String：`variable.equals("variable")`
- 可以通过**继承（inheritance）**来「覆盖（override）」方法，从而创建自己的 equals 方法
  - 继承将在下周讲解
  - `.equals()` 属于更进阶的 Java 内容，本模块不展开（在 SOE204 Advanced OOP 中讲授）

## 十六、samePerson 方法——如何比较两个 Person 对象

- 可以假设：两个人的 name、id、gender 都相同，就视为同一个人
- 因此创建一个方法：
  - 返回 boolean（相同 true、不同 false）
  - 用 getters 比较
  - 比较 'this' 对象（当前对象）与传入的对象（'that'）

```java
public boolean samePerson(Person that) {
    if(!this.name.equals(that.getName())){
        return false;
    }
    if(!this.gender.equals(that.getGender())){
        return false;
    }
    if(this.idNumber != that.getIdNumber()){
        return false;
    }
    return true;
}
```

调用方式：

```java
Person p1 = new Person("James Bond", "M", "London", "1921-11-11", 007);
Person p2 = new Person("Jackie Chan", "M", "Hong Kong", "1954-4-7", 1);
boolean sameP = p1.samePerson(p2);
```

逻辑：`this.name = "James Bond"`，`that.getName() = "Jackie Chan"`，不相等就 `return false`；**任何属性不匹配就返回 false，全部匹配才返回 true**。String 字段之间比较用 `.equals()`（内容比较），int 字段用 `!=`/`==` 直接比较。

## 十七、.toString() 方法——显示信息

- 记住对象是指针而不是值
- 所有 Java 对象都有一个 `toString()` 方法，默认实现没什么用：

```java
System.out.println("Person 1 " + p1);
// Person 1 lecture5.Person@15db9742
```

（讲义中该处打印输出形如 `lecture5.Person@15db9742`、数组则形如 `[Lecture6.Person;@15db9742`，即「类名@哈希地址」，是对象/数组的引用，并非有用的内容）

- 需要在数据类中**自己定义 toString 方法**，它应打印对象中所有数据字段（实例变量）的值
  （讲义中该方法的具体实现代码未在提取文本中显示，思路即为返回包含各字段值的字符串）

**至此 Person 数据类拥有：**
- 私有数据字段（实例变量）
- 构造器
- public getter 方法
- 已封装（encapsulated）
- 不可变（immutable）
- 用于打印对象值的 toString() 方法

## 十八、与数组结合使用

创建 3 个人的数组：

```java
Person[] people = new Person[3];

people[0] = p1;
people[1] = p2;
people[2] = new Person("Diana Rigg", "F", "London", "1943-8-21", 2);
```

用 for 循环遍历数组——例如显示每个人的名字：

```java
for (int i = 0; i < people.length; i++) {
    System.out.println("Name is " + people[i].getName());
}
```

也可以用 toString() 显示全部信息：

```java
for (int i = 0; i < people.length; i++) {
    System.out.println("Name is " + people[i].toString());
}
```

## 十九、课堂复习问题（思考题）

1. 为什么程序员要把代码拆成更小的方法/函数，而不是把一切写在 main 方法里？
2. 为什么要在编程中使用类/对象？（设想一个存储几百名学生信息的程序：创建 Student 类和一个个 Student 对象，为什么比把全部信息存在分开的变量里更好？）
3. 为什么封装很重要？把 Java 类里所有变量都设为 public 为什么不好？又如何让程序的其他部分仍能访问所需信息？

## 二十、本周小结

- 对象、属性与方法（Objects, Attributes and Methods）
- 构造器与 this（Constructor and this）
- public 与 private
- static 与非 static
- 比较两个对象（== 与自定义方法）
- 对象与数组

---

## 实验（Lab 6）总结

### 实验任务一：Clock 类（24 小时制时钟）

**目标**：补全表示 24 小时制时间的 Clock 类（如 00:00、15:30、23:59）：
- 时间以小时（00–23）和分钟（00–59）度量
- 时间从 00:00（最早）到 23:59（最晚）有序排列
- 提供骨架文件 Clock.java，在其上补全

**练习 6.1 —— 第一个构造器**
- 接收两个参数 `h` 和 `m`，创建初始时间为 h 小时 m 分钟的新时钟对象
- 测试：`new Clock(1, 0)` → 打印 `01:00`

**练习 6.2 —— 第二个构造器**
- 接收一个字符串参数 `s`，格式为两位数字 + 冒号 + 两位数字（HH:MM，如 "02:30"），创建初始时间为 HH 小时 MM 分钟的对象
- 测试：`new Clock("02:30")` → 打印 `02:30`

**练习 6.3 —— toString**
- 返回该时钟的字符串表示，格式 HH:MM：小时两位、冒号、分钟两位（如 00:00、23:59）
- 测试：`clock1`（1:00）→ `01:00`；`clock2`（02:30）→ `02:30`

**练习 6.4 —— isEarlierThan**
- 当且仅当当前时钟（this）的时间早于参数时钟（that）的时间时返回 true
- 测试：`clock1.isEarlierThan(clock2)` → true

**练习 6.5 —— tick**
- 把当前时钟加 1 分钟：01:00 的 1 分钟后是 01:01；23:59 的 1 分钟后是 00:00
- 测试：`clock1.tick()` 后打印 → `01:01`

**练习 6.6 —— tock**
- 把当前时钟加 delta 分钟（delta 为正整数）：02:30 过 100 分钟后是 04:10
- **注意：不允许调用 CW1 #7.5 中的 tick() 方法**（即不要循环调用 tick，应直接通过算术一次性计算）
- 测试：`clock2.tock(100)` 后打印 → `04:10`

**涉及的知识点与关键写法提示：**
- 构造器重载（两个构造器：`Clock(int h, int m)` 与 `Clock(String s)`）
- 私有实例变量（小时、分钟）；覆盖 toString()
- 解析字符串：用 `s.substring(0, 2)` 取小时、`s.substring(3, 5)` 取分钟，再用 `Integer.parseInt(...)` 转成 int
- 补零格式化：`String.format("%02d:%02d", h, m)` 可输出两位数字
- isEarlierThan：先比较小时，小时相同再比较分钟；相等时返回 false（「严格早于」）
- tick/tock 的进位：分钟加 delta 后 `% 60` 取分钟，加上进位后 `% 24` 取小时（处理 23:59 → 00:00 的环绕）

### 实验任务二：挑战题 —— Temperature 类

**目标**：补全 Temperature 类：内部以摄氏度（Celsius）存储温度，并提供以摄氏度或华氏度（Fahrenheit）读取/设置的方法。提供骨架文件 Temperature.java。

**要求：**
1. 一个私有实例变量：`private double celsius`
2. 无参构造器：把温度设为 0.0 °C
3. 单参构造器 `Temperature(double celsius)`：以摄氏度设置初值
4. Getters：
   - `public double getCelsius()` —— 返回摄氏度值
   - `public double getFahrenheit()` —— 按公式 **F = C * 9/5 + 32** 返回等效华氏度
5. 方法/行为：
   - `public void increase(double deltaC)` —— 给当前摄氏度加 deltaC（可为负）
   - `public boolean isBelowFreezing()` —— 温度严格小于 0.0 °C 时返回 true，否则 false
   - `public String toString()` —— 返回形如 `"0C (32F)"` 的字符串（四舍五入到最接近的整数）

**测试用例：**

```java
// Example 1: default constructor + getters + toString
Temperature t0 = new Temperature();         // 0.0°C
System.out.println(t0.getCelsius());        // -> 0.0
System.out.println(t0.getFahrenheit());     // -> 32.0
System.out.println(t0);                     // -> 0C (32F)

// Example 2: increase and freezing check
Temperature t1 = new Temperature(-1.5);
System.out.println(t1.isBelowFreezing());   // -> true
t1.increase(3.0);                           // now 1.5°C
System.out.println(t1.isBelowFreezing());   // -> false
System.out.println(t1.getFahrenheit());     // -> 34.7 (approximately)
```

**涉及的知识点与关键写法提示：**
- 构造器重载（无参 + 单参）；私有字段 + getters（封装）
- 换算公式：`F = C * 9/5 + 32`；注意用 `9.0/5` 或 `celsius * 9 / 5.0`，避免整数除法截断
- 四舍五入：用 `Math.round(...)` 得到最接近的整数，再拼成 `"0C (32F)"` 格式
- isBelowFreezing：`celsius < 0.0`（严格小于）
- 完成后由 TA 检查即可离开实验室；提前完成可做其他在线练习

---

## 练习/考试要点

**高频考点**

1. **构造器规则**：名字与类名完全一致（唯一以大写开头的方法）、**没有返回类型**（连 void 都不能写）、用 `new` 调用；一个类可以有多个构造器（重载），但至少一个；一旦自己定义了构造器，默认无参构造器就不存在了（Temperature 的无参构造器需要显式写出来）
2. **this 关键字**：区分实例变量与同名局部变量/参数（`this.name = name`）；`this.` 代表当前对象，可访问自己的变量和方法
3. **封装三要素**：字段全 private → 提供 public getters（必要时 setters）→ 外部只能通过方法访问。考题常问「为什么不能把变量都设成 public」（数据隐藏、防止随意修改、可加校验、便于维护）
4. **static vs 非 static**：static 字段整个类只有一份、所有对象共享——后创建的对象会覆盖前面对象的值（如 Person 的 name 设为 static 后，两个人同名）；实例变量每个对象各一份。main 必须 static；static 上下文中不能直接使用实例变量
5. **== 与 .equals()**：
   - 基本类型：`==` 比较值
   - 对象：`==` 比较**地址/引用**；两个 `new` 出来的内容相同的对象 `==` 为 false
   - 字符串内容比较用 `.equals()`；自定义类比较需自己写方法（如 samePerson：任一属性不匹配返回 false，全匹配才返回 true）
6. **引用赋值**：`person2 = person1` 复制的是地址，两变量指向同一对象，改一个另一个也变（「Name is David」例题）；原来的 Ben 对象无人引用（可被垃圾回收）
7. **直接打印对象/数组**输出的是引用（形如 `Person@15db9742`、`[Lecture6.Person;@15db9742`）；覆盖 toString() 才能输出有意义的内容
8. **对象数组**：`Person[] people = new Person[3]` 只是创建了 3 个**空引用（null）**的数组，每个元素必须再 `new` 实例化后才能调用方法，否则抛 NullPointerException

**易错点**

- 构造器写了返回类型（如 `public void Person(...)`）——这是普通方法而不是构造器
- Clock 的 toString 忘记补零：1:0 必须输出 `01:00` 而不是 `1:0`（用 `String.format("%02d:%02d", ...)`）
- 解析 "02:30" 时忘记 `Integer.parseInt`：`charAt` 取到的是字符，需减去 `'0'`，或直接用 `substring` + `parseInt`
- 时间环绕：23:59 加 1 分钟 → 00:00（分钟 `% 60`、小时 `% 24`）；tock 不要循环调用 tick（题目规定不允许，且应直接算术计算）
- isEarlierThan 是「严格早于」：相等时间要返回 false；先比小时、小时相同再比分钟
- 华氏度换算整数除法：`celsius * 9 / 5 + 32` 会因 `9/5` 整数除法出错，用 `9.0/5` 或 `* 9 / 5.0`
- `007` 这种前导零字面量在 Java 中是**八进制**（等于 7），`08`、`09` 会编译报错——实际代码中 ID 应写成十进制数

**做题技巧**

- 写数据类按固定套路：① private 实例变量 → ② 构造器（参数赋给 `this.字段`）→ ③ public getters → ④ toString（返回拼接好的字符串）→ ⑤ 需要时写比较/行为方法
- 比较两个对象：基本类型字段用 `==`/`!=`，String 字段用 `.equals()`
- 数值类习题（Clock、Temperature）：先想清楚「内部存储什么单位/字段」，再在 getter/toString 里做换算或格式化
- 动手前先跑题目给的测试用例（打印结果应与箭头后一致），再自行补充边界测试（00:00、23:59、相等时间、负数 delta 等）

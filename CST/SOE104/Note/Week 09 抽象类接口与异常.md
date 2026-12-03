---
tags: [SOE104, 课程笔记]
week: 09
---

# Week 09 抽象类接口与异常

## 讲义部分（Lecture 9：OOP Principles, Polymorphism, Abstract Classes, Interfaces, and Exception Handling）

### 课程导览

- 上周回顾（Week 6 / Week 8）：类与对象、构造器、实例/类变量与方法、`extends`、重载 vs 重写、多态/动态方法选择
- 本周内容：
  - OOP 三大原则：封装（Encapsulation）、继承（Inheritance）、多态（Polymorphism）
  - 抽象类（Abstract Classes）与接口（Interfaces）
  - 异常（Exception）：抛出异常（Throwing）、处理异常（Handling）

---

## Part 1：OOP 原则

### 面向对象编程（Object-oriented Programming）

- 目标：设计软件来**建模并模拟真实世界**——因为我们了解真实世界是如何运作的
- OOP = 基于"类作为数据类型"的编程：
  - 类（class）是实例/对象（instances/objects）的模板
- 识别实例的组成部分：
  - 实例"拥有/知道"什么 → **实例变量（instance variables）**
  - 实例"做什么" → **实例方法（instance methods）**

### 过程式编程（Procedural Programming）

- OOP 出现之前是过程式编程：告诉计算机做这个，然后做那个……
- 过程式编程是**动词导向（verb-oriented）**的；面向对象编程是**名词导向（noun-oriented）**的

### OOP 的特性

- OOP 特性：
  - 类型检查 type checking（W1）：更容易避免和发现错误
  - 封装 encapsulation（W6）：隐藏信息，使程序更健壮
  - 继承与多态 inheritance and polymorphism（W8）：实现代码复用
- 其他（非 OOP 专属）编程特性：
  - 递归 recursion：函数调用自身的编程技巧（W12 会讲）
  - 不可变性 immutability：保证程序数据稳定
    - 把实例变量声明为 `final`（W8）时，你承诺只给它赋一次值
    - 更多内容见 SOE204 Advanced OOP 课程

### 运行示例：Demon Slayer Corps（鬼杀队）

- 继续使用鬼杀队作为本讲的贯穿示例
- 回顾 Lecture 8 建立的四个类：
  - `Swordsman`：普通剑士
  - `Successor`：更强的剑士
  - `Pillar`：更强的剑士（柱）
  - `DemonSlayerCorps`：实例化一支剑士队伍
- 本讲将添加更多元素来复习并演示 OOP 原则

### 复习：封装（Encapsulation）

- **定义**：通过隐藏信息把客户端（clients）与实现（implementations）分离的过程
- 使用封装可以：
  - 支持模块化编程（modular programming）
  - 便于调试（debugging）
  - 让程序代码更清晰

### 封装：private

- 把实例变量（或方法）声明为 `private`：
  - 使任何客户端（其他类中的代码）**无法直接访问**该实例变量（或方法）
- private 方法也叫**辅助方法（helper methods）**：
  - 用于帮助编写实例方法
  - 不应被客户端类使用

#### 课堂测验 9.1：实例变量

题目：要记录 Swordsman 的生命值（health point），在 Swordsman 类中如何添加该实例变量？

```java
public class Swordsman {
    // instance variables
    ...                                            ?
    // constructors, instance methods
    ...
}
```

选项：

- `double healthPoint;`
- `public double healthPoint;`
- `private double healthPoint;`
- `private final double healthPoint;`

✅ 答案：`private double healthPoint;`（封装：字段应私有，需自己补上 getter/setter）。`public` 会破坏封装；`final` 则无法在受伤时修改生命值。

### 封装：限制出错的可能性

- 封装还能帮助程序员确保代码按预期运行
- 例如剑士的生命值：
  - 从 100.0 开始
  - 始终在 0.0 到 100.0 之间
  - 受到伤害点数后减少
  - 一旦降到 0.0，他就死亡并永远保持 0.0

#### 课堂测验 9.2：构造器

题目：生命值初始为 100.0，在构造器中如何初始化？

```java
public class Swordsman {
    public Swordsman(String name) {
        this.name = name;                         ?
        ...
    }
}
```

选项：

- `healthPoint = 100.0;`
- `double healthPoint = 100.0;`
- `private double healthPoint = 100.0;`
- `private double healthPoint == 100.0;`

✅ 答案：`healthPoint = 100.0;`（直接给字段赋值）。`double healthPoint = 100.0;` 声明的是**局部变量**，会遮蔽字段；`==` 是比较运算不是赋值。

#### 课堂测验 9.3：重载

题目：初始生命值也可以通过构造器参数传入，如何初始化？

```java
public class Swordsman {
    public Swordsman(String name, double healthPoint) {
        this(name);                                              ?
        ...
    }
}
```

选项：

- `healthPoint == healthPoint;`
- `healthPoint = healthPoint;`
- `this.healthPoint == healthPoint;`
- `this.healthPoint = healthPoint;`

✅ 答案：`this.healthPoint = healthPoint;`（参数与字段同名，必须用 `this` 区分）。`healthPoint = healthPoint;` 是把自己赋给自己，没作用。

### 复习：this 关键字

- 在构造器（或实例方法）内部，`this` 关键字指代"正在调用该构造器（或实例方法）的那个对象"
- 用途：
  - 调用本类的其他构造器
  - 当局部变量与实例变量同名时，指代实例变量

#### 课堂测验 9.4：实例方法 1

题目：剑士受到伤害点后生命值减少；生命值始终在 0.0~100.0；一旦到 0.0 就死亡并永远保持 0.0。if 条件填什么？

```java
public double receiveDamage(double damagePoint) {
    healthPoint = healthPoint - damagePoint;
    if ( ... ) {
        healthPoint = 0.0;
        alive = false;
    }
    return healthPoint;
}
```

选项：

- `healthPoint > 0.0`
- `healthPoint = 0.0`
- `healthPoint == 0.0`
- `healthPoint <= 0.0`

✅ 答案：`healthPoint <= 0.0`（减完后若 ≤ 0 就置 0 并标记死亡）。注意：该方法返回**受伤后**的生命值；相应地需修改构造器、getter 和 setter。

#### 课堂测验 9.5：实例方法 2

题目：重载 receiveDamage 为无参版本——未指定的伤害为生命值的 10%。方法体怎么写？

```java
public double receiveDamage() {
    ...                                ?
}
```

选项：

- `0.1 * healthPoint;`
- `return 0.1 * healthPoint;`
- `receiveDamage(0.1 * healthPoint);`
- `return receiveDamage(0.1 * healthPoint);`

✅ 答案：`return receiveDamage(0.1 * healthPoint);`（调用另一个重载版本，并返回新的生命值）。`return 0.1 * healthPoint;` 返回的是伤害量而不是扣血后的生命值；没有 return 则编译错误。

### 复习：重载（Overloading）

- 重载一个构造器/方法的规则：
  - 保持相同的名字
  - 至少改变以下一项：参数个数、参数类型、参数顺序
- 思考：如果只改返回类型会怎样？（不能构成重载——仅返回类型不同不合法）
- 重载提高了代码的可读性

### 复习：继承（Inheritance）

- Java 的另一个 OOP 特性：继承（inheritance）或子类化（subclassing）
- `Pillar` 是子类（child class），继承其父类（superclass/parent class）`Swordsman` 的变量和方法
  - 实现代码复用（code reuse）
- 我们还可以在 Pillar 中**重写（override）**Swordsman 的方法
  - 重写要求签名相同（same signature = 名字 + 参数）

#### 课堂测验 9.6：重写

题目：柱（Pillar）只承受一半伤害。如何调用父类的 receiveDamage？

```java
@Override
public double receiveDamage(double damagePoint) {
    damagePoint = 0.5 * damagePoint;                         ?
    return ... ;
}
```

选项：

- `receiveDamage(damagePoint)`
- `this.receiveDamage(damagePoint)`
- `super.receiveDamage(damagePoint)`
- `super.this.receiveDamage(damagePoint)`

✅ 答案：`super.receiveDamage(damagePoint)`（用 `super` 调用父类被重写的方法；直接调用会无限递归调用自己）。

### protected 访问修饰符

- 在**父类**中声明为 `protected` 的实例变量或方法，可以在其**子类**中访问
- 示例：子类可以直接使用继承来的 protected 字段

```java
public class Swordsman {
    protected int numDemonsKilled;
}

public class Pillar extends Swordsman {
    @Override
    public String toString() {
        return type + " Pillar " + getName() + " has killed " +
               numDemonsKilled + " demons";
    }
}
```

### 默认（default）访问修饰符

- Java 有四种访问修饰符，可见性递增顺序为：
  **private → default（不写修饰符）→ protected → public**

| 访问修饰符 / 来源 | 同一个类 Same Class | 同一个包 Same Package | 不同包子类 Subclass in Different Package | 不同包非子类 Different Package |
| --- | --- | --- | --- | --- |
| `private` | ✓ | ✗ | ✗ | ✗ |
| （无修饰符） | ✓ | ✓ | ✗ | ✗ |
| `protected` | ✓ | ✓ | ✓ | ✗ |
| `public` | ✓ | ✓ | ✓ | ✓ |

### 多态（Polymorphism）

- Polymorphism ≈ many forms（多种形态）
- Java 中的多态 ≈ 执行**同一个动作**，但以**不同的方式**执行
- Java 的两种多态：
  - **编译期/静态多态（compile time / static polymorphism）**：通过方法重载（overloading）实现
  - **运行期/动态多态（runtime / dynamic polymorphism）**：通过方法重写（overriding）实现

#### 课堂测验 9.7：多态

题目：用 Swordsman 类型的变量引用 Pillar 对象，并对其调用 `receiveDamage(10)`，输出是什么？

```java
public static void main(String[] args) {
    Swordsman kyojuro = new Pillar("Kyojuro", 1000, "Fire");
    System.out.println(kyojuro.receiveDamage(10));
}
```

选项：

- 无输出，编译错误
- `90.0`，因为调用的是 Swordsman 的 receiveDamage
- `95.0`，因为调用的是 Pillar 的 receiveDamage

✅ 答案：输出 `95.0`，调用的是 **Pillar** 的 receiveDamage（柱只承受一半伤害：10 × 0.5 = 5，100 − 5 = 95.0）。

### 动态方法选择（Dynamic Method Selection）

```java
Swordsman kyojuro = new Pillar("Kyojuro", 1000, "Fire");
//   静态类型 static type      动态类型 dynamic type
```

- 变量声明类型是**静态类型**，实际创建的对象类型是**动态类型**
- 当 JVM 调用实例方法时，它根据**动态类型**定位要执行的方法
  - 这种动态多态的形式称为**动态方法选择（dynamic method selection）**
- 更多内容见 SOE204：Advanced OOP 课程

---

## Part 2：抽象类、接口与异常

本部分学习：抽象类、接口、异常（何时需要抛出异常、如何抛出异常、如何捕获异常）。本课程只涉及这些主题的皮毛，更多内容在 SOE204 深入学习。

### 抽象类（Abstract Classes）

- 抽象类定义一个"抽象类别"的对象：

```java
public abstract class Animal {
    ...
    public abstract String makeSound();
    ...
}

public class Dog extends Animal {
    ...
    public String makeSound() {
        return "woof";
    }
    ...
}

public class Cat extends Animal {
    ...
    public String makeSound() {
        return "meow";
    }
    ...
}
```

- **不能实例化**抽象类的对象，但可以把抽象类用作数据类型：

```java
public static void main(String[] args) {
    Animal myAnimal = new Animal();   // ❌ 不允许，会导致编译错误

    Animal[] animalFarm = new Animal[4];   // ✅ 这是允许的
    animalFarm[0] = new Dog();
    animalFarm[1] = new Cat();
    animalFarm[2] = new Cat();
    animalFarm[3] = new Dog();

    for (int i = 0; i < animalFarm.length; i++) {
        System.out.println(animalFarm[i].makeSound());
    }
}
```

抽象类可以包含：

- **抽象方法（abstract methods）**：
  - 只声明、不实现的方法，必须在具体的（非抽象）子类中实现（重写）
  - 抽象方法只能存在于抽象类中
- **具体（非抽象）方法（concrete methods）**
- **字段（fields）**
- **构造器（constructors）**

### 抽象类的子类

- **非抽象（具体，concrete）子类**继承抽象父类：**必须实现所有抽象方法**：

```java
abstract class A {
    abstract void m();
}

class B extends A {
    void m() {
        ...
    }
}
```

- **抽象子类**继承抽象父类：可以**选择**：
  - 实现继承来的抽象方法，**或者**
  - 把实现抽象方法的义务**推迟**给它的非抽象子类

```java
abstract class A {              abstract class A {
    abstract void m();              abstract void m();
}                               }

abstract class B extends A {    abstract class B extends A {
                                    void m() {
}                                   }
                                }

class C extends B {             class C extends B {
    void m() {                  }
    }
}
```

（左：B 推迟实现，C 实现；右：B 实现，C 无需再实现）

#### 课堂测验 9.8：抽象类

```java
abstract class X {
    abstract void methodX();
}

class Y extends X {
}

class Z extends Y {
    void methodX () {
    }
}

public class Test {
    public static void main(String[] args) {
        Z obj = new Z();
    }
}
```

程序执行时会怎样？

- 编译错误，因为 Y 不是 abstract
- 编译错误，因为 Z 不是 abstract
- 运行时错误，因为抽象类被实例化
- 对象 obj 被创建

✅ 答案：**编译错误，因为 Y 不是 abstract**——Y 继承了抽象方法 methodX 却没有实现，也没有声明为 abstract；Z 实现了 methodX 所以没问题。

> **怎么改才能运行？** 两种修法任选其一：
>
> ① 把 Y 声明为 abstract（最小改动）：`abstract class Y extends X { }`，实现义务继续推迟给 Z，Z 实现后即可 `new Z()`，程序正常运行（无输出，答案变为「对象 obj 被创建」）；
>
> ② 让 Y 自己实现：`class Y extends X { void methodX() { } }`，Y 变成具体类，Z 可保留覆写也可删掉。
>
> 规则：**非抽象子类必须实现父类所有抽象方法**，否则必须声明为 abstract；实现时签名一致、可见性不能降低。

### 接口（Interfaces）

- 接口是一种"类似类"的构造，**只包含抽象方法和常量**
- 意图：规定一个类**承诺提供的行为**
  - 例：规定对象是 comparable（可比较）、edible（可食用）、cloneable（可克隆）……

```java
public interface Edible {
    public abstract String howToEat();
}

public class Chicken extends Animal implements Edible {
    public String howToEat() {
        return "Chicken: Fry it";
    }
    public String makeSound() {
        return "bock bock";
    }
}
```

- 一个类**可以实现多个接口**，但**只能继承一个父类**：

```java
public interface Swimmer {
    public abstract void swim();
}

public class Duck extends Animal implements Edible, Swimmer {
    public String howToEat() {
        return "Duck: Roast it";
    }
    public void swim() {
        System.out.println("The duck paddles across the pond.");
    }
    public String makeSound() {
        return "quack quack";
    }
}
```

### 接口 vs 类：何时用哪个？

- 用**继承**（父类/子类）表达强的"is-a"（**是一个**）父子关系
- 用**接口**表达较弱的"has this capability"（**具备某种能力**）关系
  - 例：许多互不相关的类都可以是 Comparable

#### 课堂测验 9.9：Edible 接口

```java
public class Banana extends Edible {
    String howToEat() {
        return 'Peel and eat';
    }
}
```

Banana 类有什么问题？

- 应该用 implements 而不是 extends
- howToEat() 必须是 public
- howToEat() 必须返回 String
- 以上全部

✅ 答案：**以上全部**——接口用 `implements` 实现；接口方法默认 `public`，实现时不能降低可见性；`'Peel and eat'` 是单引号 char 字面量，不是 String。

### 异常（Exceptions）

#### ArrayIndexOutOfBoundsException

- 我们之前已经见过异常被抛出：
  - 程序运行时尝试访问非法数组下标，会抛出 **ArrayIndexOutOfBoundsException** 对象
- 异常对象包含：异常名 + 相关的原因错误消息（a related cause-of-error message）

#### 运行时错误（Runtime Error）

- 程序运行时发生意外情况时，**JVM 会抛出一个异常对象**
  - 而不是返回一个特殊值（例如 String 的 `indexOf` 找不到目标时返回 -1）

```java
Scanner sc = new Scanner(System.in);
int n = Integer.parseInt(sc.nextLine());   // 试着输入一个 0！
System.out.println(1/n);
```

#### 抛出我们自己的异常对象

- 当发生意外情况时，我们可以在函数（静态方法）或方法（实例方法）中抛出一个异常对象
  - 例：自己实现整数除法函数，除数为 0 时抛出 ArithmeticException 对象
  - **throw 会结束函数的执行**（走异常执行路径）

```java
public static int myIntDiv(int a, int b) {
    if (b == 0)
        throw new ArithmeticException("Cannot divide by zero!");
    else
        return a / b;
}
```

#### 捕获异常对象（1）

- 之后，调用该函数的方法可以**捕获**异常：
  - **try 块**：把有风险的方法调用放进来，以及执行正常时接下来要做的事

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    int n = Integer.parseInt(sc.nextLine());
    try {
        System.out.println(myIntDiv(1, n));
    }
    catch (ArithmeticException e) {
        System.out.println("You entered a zero!");
    }
}
```

#### 捕获异常对象（2）

- **catch 块**：如果捕获到异常，改做什么
- 如果 try 块中**任何位置**抛出异常，程序执行**立即跳转到 catch 块**；之后继续向下执行

#### 显示错误消息

- 抛出异常时，错误消息被传给异常构造器
- 在捕获到的异常对象上调用 **`getMessage()`** 方法取回该消息：

```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    int n = Integer.parseInt(sc.nextLine());

    try {
        System.out.println(myIntDiv(1, n));   // 被捕获的异常对象命名为参数 e
    }
    catch (ArithmeticException e) {
        System.out.println(e.getMessage());
    }
}
```

#### 课堂测验 9.10：抛出 IllegalArgumentException

题目：剑士受到的伤害点数必须为正数；否则参数非法，抛出 IllegalArgumentException。填空：

```java
public double receiveDamage(double damagePoint) {        ?
    if ( ... )
        throw ...                                        ?
    healthPoint = healthPoint - damagePoint;
    // code omitted
    return healthPoint;
}
```

选项：

- `damagePoint > 0.0`　　`new IllegalArgumentException();`
- `damagePoint > 0.0`　　`IllegalArgumentException();`
- `damagePoint <= 0.0`　　`new IllegalArgumentException();`
- `damagePoint <= 0.0`　　`IllegalArgumentException();`

✅ 答案：`if (damagePoint <= 0.0) throw new IllegalArgumentException();`——**非法时**（≤ 0）抛出，且 throw 必须 `new` 一个异常对象。

#### 课堂测验 9.11：捕获 IllegalArgumentException

题目：main 方法中调用 receiveDamage，catch 括号里填什么？

```java
try {
    double newHP = kyojuro.receiveDamage(-10);
    System.out.println(newHP);
}
catch ( ... ) {
     System.out.println("Illegal non-positive damage point detected");
}
```

选项：

- `IllegalArgumentException`
- `IllegalArgumentException iae`
- `IllegalArgumentException()`
- `new IllegalArgumentException()`

✅ 答案：`IllegalArgumentException iae`——catch 需要"异常类型 + 变量名"，不能只写类型，也不需要 new。

#### 常用异常类

- 本入门课程常用异常类：
  - `ArrayIndexOutOfBoundsException`（数组下标越界）
  - `ArithmeticException`（如除以零）
  - `IllegalArgumentException`（非法参数）
  - `NumberFormatException` —— `parseInt`/`parseDouble` 无法把给定 String 解析成 int/double 时抛出
- 后续课程还会介绍与 I/O 或数据结构相关的更多异常……

---

## OOP 概念的优势

1. **简单性 Simplicity**：OOP 对象建模真实世界对象，降低复杂度、程序结构清晰
2. **模块化 Modularity**：每个对象是独立实体，内部运作与系统其他部分解耦
3. **可修改性 Modifiability**：类内部的修改不影响程序其他部分——外部世界访问一个类只能通过方法这个公共接口
4. **可扩展性 Extensibility**：添加新功能或适应环境变化，只需引入少量新对象并修改一些现有对象
5. **可维护性 Maintainability**：对象可以单独维护，使定位和修复问题更容易
6. **可复用性 Reusability**：对象可以在不同程序中复用

---

## 注释与命名规范：写出可读代码

### 为什么可读性重要

- 代码被**阅读**的次数远多于被**编写**的次数
- 其他开发者（或几个月后的你）必须能快速理解你的代码
- 可读代码减少 bug、加速调试、改善协作

### 两个关键习惯

- 使用合适的**命名规范**——清晰、一致、有意义的标识符
- 添加**有用的注释**——解释理由、意图和设计，而不只是语法
- 目标：让代码通过结构和命名"自我解释"，注释只在必要时出现

### 注释规范

- **为什么注释**：
  - 澄清"为什么这么做"，而不只是"怎么做"
  - 传达假设、边界情况或设计权衡
  - 帮助他人快速理解你的逻辑
- **何时注释**：
  - 每个类/方法的开头（目的、参数、返回值）
  - 复杂逻辑或意外行为之前
  - TODO 或需要未来注意的说明
- **如何注释**：
  - `//` 单行注释：简短说明
  - `/* ... */` 块注释：较长的解释

### 命名规范

- 通用原则：名字要有描述性且一致；清晰优先于简短，避免模糊的缩写
- 命名规则：
  - **类 / 接口：PascalCase** → `LibraryBook`、`UserAccount`
  - **方法 / 变量：camelCase** → `borrowBook()`、`totalPrice`
  - **常量：UPPER_CASE_WITH_UNDERSCORES** → `MAX_USERS`、`DEFAULT_PORT`
- 最佳实践：
  - 类 → **名词**（表示对象）
  - 方法 → **动词**（表示动作）
  - 变量 → 有意义的状态或数量
  - 跨文件保持一致

### 常见错误与改进

| 坏实践 | 问题 | 更好的写法 | 为什么更好 |
| --- | --- | --- | --- |
| `int x;` | 太模糊 | `int studentCount;` | 说明这个数代表什么 |
| `public void d()` | 目的不明 | `public void deposit()` | 使用动作动词 |
| `class mngr {}` | 大小写错误、名字不清 | `class AccountManager {}` | 遵循 PascalCase、有意义的名词 |
| `final int limit = 10;` | 常量未大写 | `final int MAX_LIMIT = 10;` | 遵循常量命名规则 |
| `// increment i` | 废话注释 | （删掉它） | 避免陈述显而易见的事 |
| `// Fix this later` | 无用且含糊 | `// TODO: Handle negative input case` | 给出清晰的未来行动 |
| `/** Returns area */` | 太短 | `/** Returns the area of a circle given its radius. */` | 完整描述 |

关键点：好名字和简洁注释能减少额外解释的需要——**最好的代码是自解释的**。

---

## 课堂小结

本讲学会了：

- 如何用**封装**限制访问
- 如何用**继承**复用代码
- 如何用**重载和重写**实现多态
- 如何实现**抽象类**来定义抽象类别的对象
- 如何实现**接口**来定义对象可以拥有的能力
- 如何**抛出和捕获**表示异常情况的异常
- 如何用**注释和命名规范**提升代码可读性

---

## 实验部分（Lab 9 — Exceptional Clocks 异常时钟）

实验主题：**Abstract Classes, Interfaces, Polymorphism, and Exceptions**

### 实验总体结构

- 每个时钟 tick（滴答）时前进一分钟；之后发生什么取决于时钟类型
- 类/接口设计：
  - 接口 **`Tickable`**：定义可以 `tick()` 的对象
  - 抽象类 **`Clock`**：实现 `Tickable`、存储时间、声明抽象方法 `afterTick()`
  - 具体类 **`BasicClock`**：继承 `Clock`，安静地前进
  - 接口 **`SoundMaker`**：定义可以 `playSound()` 的对象
  - 具体类 **`AlarmClock`** 和 **`CuckooClock`**：都继承 `BasicClock` 并实现 `SoundMaker`

### Exercise 9.1 — Clock 与 BasicClock

任务要求：

- 定义接口 `Tickable`，含方法 `void tick()`
- 声明抽象类 `Clock` 实现 `Tickable`；存储 hours（0–23）和 minutes（0–59），并声明 `protected abstract void afterTick()`
- 实现构造器 `Clock(int h, int m)`：小时只接受 0~23、分钟只接受 0~59，非法值抛 `IllegalArgumentException`
- `BasicClock` 继承 `Clock`：构造器调用 `super(h, m)`；`afterTick()` 为空实现
- 使用**已提供**的 `toString()` 方法以 HH:MM 显示时间
- `tick()` 在 Exercise 9.3 中完成

测试用例：

```java
System.out.println(new BasicClock(1, 0)); // 01:00
new BasicClock(50, 0);                    // Throws an exception
```

关键代码写法：

```java
public interface Tickable {
    void tick();
}

public abstract class Clock implements Tickable {
    protected int hours;
    protected int minutes;

    public Clock(int h, int m) {
        if (h < 0 || h > 23 || m < 0 || m > 59) {
            throw new IllegalArgumentException();
        }
        this.hours = h;
        this.minutes = m;
    }

    protected abstract void afterTick();

    // toString() 已提供，显示 HH:MM
}

public class BasicClock extends Clock {
    public BasicClock(int h, int m) {
        super(h, m);
    }

    @Override
    protected void afterTick() {
        // 空实现：基础时钟安静地前进
    }
}
```

### Exercise 9.2 — 从字符串构造时钟

任务要求：

- 在抽象类中实现 `Clock(String s)`
- 添加 `BasicClock(String s)`，用 `super(s)` 委托给 Clock 的构造器
- 字符串必须是**恰好"两位数字 + 冒号 + 两位数字"**（HH:MM），且表示 00:00 到 23:59 的合法时间
- 非法输入抛 `IllegalArgumentException`

测试用例：

```java
System.out.println(new BasicClock("02:30")); // 02:30
new BasicClock("2:30");                      // Throws an exception
new BasicClock("50:00");                     // Throws an exception
```

关键代码写法：

```java
public Clock(String s) {
    if (s == null || s.length() != 5 || s.charAt(2) != ':') {
        throw new IllegalArgumentException();
    }
    int h = Integer.parseInt(s.substring(0, 2));
    int m = Integer.parseInt(s.substring(3, 5));
    if (h < 0 || h > 23 || m < 0 || m > 59) {
        throw new IllegalArgumentException();
    }
    this.hours = h;
    this.minutes = m;
}

// BasicClock 中：
public BasicClock(String s) {
    super(s);
}
```

要点：`"2:30"` 长度不足 5、`"50:00"` 小时越界，都要被拒绝。

### Exercise 9.3 — 推进时间

任务要求：

- 在 `Clock` 中实现 `tock(int delta)`：
  - 时间前进 delta 分钟，**跨午夜时回绕**（wrap around at midnight）；delta 为 0 时时间不变
  - delta 为负数时抛 `IllegalArgumentException`，消息为 `"Illegal negative delta "` 后跟该数值
  - 实现无参 `tock()`，但**不要通过调用 tick() 来实现**
- 在 `Clock` 中实现 `tick()`：
  - 调用 `tock(1)`，然后在**更新后的时间**上调用一次 `afterTick()`

测试用例：

```java
BasicClock clock = new BasicClock("23:59");
clock.tick();
System.out.println(clock); // 00:00
clock.tock(100);
System.out.println(clock); // 01:40
clock.tock(-50);           // Illegal negative delta -50
```

关键代码写法：

```java
public void tock(int delta) {
    if (delta < 0) {
        throw new IllegalArgumentException("Illegal negative delta " + delta);
    }
    int total = hours * 60 + minutes + delta;
    total = total % (24 * 60);   // 跨午夜回绕
    hours = total / 60;
    minutes = total % 60;
}

public void tock() {
    tock(1);   // 不要调用 tick()：tick() 会额外触发 afterTick()
}

public void tick() {
    tock(1);
    afterTick();   // 在更新后的时间上调用一次
}
```

要点：先把 delta 为负的情况排除再计算（避免负数取模）；`tick()` = 推进 1 分钟 + 一次 `afterTick()`。

### Exercise 9.4 — AlarmClock 与 CuckooClock

任务要求：

- 定义接口 `SoundMaker`，含方法 `void playSound()`
- 实现具体类 `AlarmClock` 和 `CuckooClock`：都继承 `BasicClock`、实现 `SoundMaker`、重写 `afterTick()`
- **AlarmClock(int h, int m, int alarmH, int alarmM)**：
  - 初始化时钟，并用相同的小时/分钟范围（0–23 / 0–59）**校验闹钟时间**，非法抛 `IllegalArgumentException`
  - `afterTick()` 中：新时间与闹钟时间一致时调用 `playSound()`
  - `playSound()` 打印**一行** `"Beep beep beep beep!"`
- **CuckooClock(int h, int m)**：
  - 用给定小时、分钟初始化时钟
  - `afterTick()` 中：新分钟为 00 时调用 `playSound()`
  - `playSound()` 在**三个单独的行**上打印 `"Cuckoo!"`

关键代码写法：

```java
public interface SoundMaker {
    void playSound();
}

public class AlarmClock extends BasicClock implements SoundMaker {
    private int alarmH;
    private int alarmM;

    public AlarmClock(int h, int m, int alarmH, int alarmM) {
        super(h, m);
        if (alarmH < 0 || alarmH > 23 || alarmM < 0 || alarmM > 59) {
            throw new IllegalArgumentException();
        }
        this.alarmH = alarmH;
        this.alarmM = alarmM;
    }

    @Override
    protected void afterTick() {
        if (hours == alarmH && minutes == alarmM) {
            playSound();
        }
    }

    @Override
    public void playSound() {
        System.out.println("Beep beep beep beep!");
    }
}

public class CuckooClock extends BasicClock implements SoundMaker {
    public CuckooClock(int h, int m) {
        super(h, m);
    }

    @Override
    protected void afterTick() {
        if (minutes == 0) {
            playSound();
        }
    }

    @Override
    public void playSound() {
        System.out.println("Cuckoo!");
        System.out.println("Cuckoo!");
        System.out.println("Cuckoo!");
    }
}
```

#### 测试多态

```java
Tickable[] clocks = {
    new BasicClock(5, 59),
    new AlarmClock(5, 59, 6, 0),
    new CuckooClock(5, 59)
};

for (int i = 0; i < clocks.length; i++) {
    clocks[i].tick();
}
```

- 三个时钟都前进到 06:00；基础时钟保持安静，闹钟响一次，布谷鸟钟打印三行
- 用**接口类型数组**存放不同实现类的对象 → 多态

```java
SoundMaker sound = new AlarmClock(5, 59, 6, 0);
sound.playSound(); // 立即播放声音
```

- 直接调用 `playSound()` **不会改变时间**（只有 tick 才推进时间）

### Lab Challenge 9 — House of Clocks（时钟之屋）

- 实现 `HouseOfClocks` 类，它**同样实现 `Tickable`**
- 把时钟存储在 `Tickable[] clocksCollection` 中；用 `numClocks` 记录时钟数量
- 屋内容纳 **1 到 24** 个时钟
- 使用**已提供**的 `printClocks()` 方法显示当前时间
- 对**单个时钟**调用 `tick()` 只推进该时钟；对**房屋**调用 `tick()` 推进屋内所有时钟

#### Challenge 9.1 — Basic Clocks

任务要求：

- 实现 `HouseOfClocks(int numClocks)`
- numClocks 必须在 1~24（含）之间，否则抛 `IllegalArgumentException`
- 用 `BasicClock` 对象填充数组：下标 0 的时钟从 00:00 开始，下标 1 从 01:00 开始，以此类推

测试用例：

```java
HouseOfClocks house = new HouseOfClocks(3);
house.printClocks();   // 00:00, 01:00, 02:00 各占一行

new HouseOfClocks(100); // Throws an exception
```

关键代码写法：

```java
public class HouseOfClocks implements Tickable {
    private Tickable[] clocksCollection;
    private int numClocks;

    public HouseOfClocks(int numClocks) {
        if (numClocks < 1 || numClocks > 24) {
            throw new IllegalArgumentException();
        }
        this.numClocks = numClocks;
        clocksCollection = new Tickable[numClocks];
        for (int i = 0; i < numClocks; i++) {
            clocksCollection[i] = new BasicClock(i, 0);
        }
    }
    // printClocks() 已提供；tick() 在 Challenge 9.3 实现
}
```

#### Challenge 9.2 — Mixed Clocks

任务要求：

- 构造器 `HouseOfClocks(int nClock, int nAlarm, int nCuckoo)`
- 按顺序存储 `BasicClock`、`AlarmClock`、`CuckooClock` 对象
- 每种数量在 0~24（含）之间，**总数**在 1~24（含）之间，否则抛 `IllegalArgumentException`
- 每个时钟从"与数组下标相同的小时"开始，分钟为 00
- 每个闹钟设置在起始时间**一小时后**，**跨午夜时回绕**

示例：

```java
HouseOfClocks house = new HouseOfClocks(1, 1, 1);
// 时钟按顺序从 00:00、01:00、02:00 开始
// 闹钟设置在 02:00 响
```

关键代码写法：

```java
public HouseOfClocks(int nClock, int nAlarm, int nCuckoo) {
    if (nClock < 0 || nClock > 24 || nAlarm < 0 || nAlarm > 24
            || nCuckoo < 0 || nCuckoo > 24) {
        throw new IllegalArgumentException();
    }
    numClocks = nClock + nAlarm + nCuckoo;
    if (numClocks < 1 || numClocks > 24) {
        throw new IllegalArgumentException();
    }

    clocksCollection = new Tickable[numClocks];
    int index = 0;
    for (int i = 0; i < nClock; i++, index++) {
        clocksCollection[index] = new BasicClock(index, 0);
    }
    for (int i = 0; i < nAlarm; i++, index++) {
        // 闹钟时间 = 起始时间后一小时，(index + 1) % 24 处理跨午夜
        clocksCollection[index] = new AlarmClock(index, 0, (index + 1) % 24, 0);
    }
    for (int i = 0; i < nCuckoo; i++, index++) {
        clocksCollection[index] = new CuckooClock(index, 0);
    }
}
```

#### Challenge 9.3 — 推一个时钟或所有时钟

任务要求：

- `tick(int clockIndex)`：只推进指定下标的时钟；下标非法时抛 `IndexOutOfBoundsException`，消息为 `"No clock stored at index "` 后跟非法下标
- `tick()`：实现 `Tickable` 声明的方法；按顺序循环数组，对每个存储的时钟调用一次 `tick()`；每个时钟自行处理自己的发声行为
- **一个 Tickable 变量既可以指向一个时钟，也可以指向整座房屋**（多态）

测试用例：

```java
// 先推一个时钟，再推整座房屋
HouseOfClocks house = new HouseOfClocks(3);
house.tick(0);       // 只推进第一个时钟
Tickable device = house;
device.tick();       // 推进全部三个时钟
house.printClocks(); // 00:02, 01:01, 02:01 各占一行
```

（第一个时钟被 tick 两次：00:00 → 00:01 → 00:02；其余各一次）

```java
// 推混合房屋
HouseOfClocks mixed = new HouseOfClocks(1, 1, 1);
for (int i = 0; i < 60; i++) {
    mixed.tick();
}
// 检查：闹钟在 02:00 响，布谷鸟钟在 03:00 打印三行

house.tick(100); // 期望抛出 IndexOutOfBoundsException，
                 // 消息为 "No clock stored at index 100"
```

关键代码写法：

```java
public void tick(int clockIndex) {
    if (clockIndex < 0 || clockIndex >= numClocks) {
        throw new IndexOutOfBoundsException("No clock stored at index " + clockIndex);
    }
    clocksCollection[clockIndex].tick();
}

@Override
public void tick() {
    for (int i = 0; i < numClocks; i++) {
        clocksCollection[i].tick();
    }
}
```

### 实验完成后

- 提前完成可用剩余时间做其他在线练习、Week 8 的 CW1 或小组项目（CW2）
- 完成 Lab 9 Challenge 并经 TA 检查后即可离开

---

## 练习/考试要点

### 常考概念

- **封装**：private 字段 + public getter/setter；private 方法即辅助方法（helper method）
- **四种访问修饰符**（必背）：`private` → `default`（无修饰符）→ `protected` → `public`
  - 可见范围：同类 ✓✓✓✓；同包 ✗✓✓✓；不同包子类 ✗✗✓✓；不同包非子类 ✗✗✗✓
- **重载 vs 重写**：
  - 重载：同名、参数列表不同（个数/类型/顺序），**编译期**决定（静态多态）；只改返回类型**不是**重载
  - 重写：签名（名字 + 参数）完全相同，子类覆盖父类方法，**运行期**决定（动态多态）；重写时可见性不能降低
- **静态类型 vs 动态类型**：JVM 按**动态类型**定位实例方法 → 动态方法选择（如 `Swordsman kyojuro = new Pillar(...)` 调用的是 Pillar 的方法）
- **this**：调用本类其他构造器（须在第一行）、区分字段与同名参数
- **super**：调用父类构造器（须在第一行）、调用父类被重写的方法
- **抽象类**：不能 `new`；可以作变量/数组类型；可含抽象方法（只能存在于抽象类中）、具体方法、字段、构造器
- **具体子类必须实现全部抽象方法；抽象子类可以推迟实现**（未实现抽象方法的类必须声明为 abstract，否则编译错误）
- **接口**：只含抽象方法和常量（本课程范围）；用 `implements` 实现；可实现多个接口但只能继承一个类；接口方法默认 `public abstract`，实现时必须是 `public`
- **继承 vs 接口**：强"is-a"关系 → 继承；弱"具备某种能力"关系 → 接口
- **异常**：`throw new XxxException("消息")`；`try-catch` 结构；`catch (ExceptionType e)`；`e.getMessage()` 取消息；四种常用异常类

### 易错点

- `=`（赋值）与 `==`（比较）混淆；构造器中写 `double healthPoint = 100.0;` 声明的是局部变量，遮蔽了字段
- `throw` 必须 `new` 异常对象；`catch` 里只写类型不写变量名（`catch (IllegalArgumentException)`）或写 `new` 都是错的
- 接口实现方法漏写 `public` → 编译错误；`class Banana extends Edible` 应为 `implements`
- 单引号 `'...'` 是 **char**，双引号 `"..."` 才是 **String**
- 继承抽象类的普通类漏实现抽象方法、又没声明 abstract → 编译错误（Quiz 9.8 的 Y）
- 抽象类不能实例化，但 `Animal[] animalFarm = new Animal[4];` 合法（只是不能 `new Animal()`）
- 时间推进：先排除负 delta 再计算（避免负数取模）；跨午夜回绕用总分钟数对 `24*60` 取模
- `tick()` = `tock(1)` + `afterTick()`；实现无参 `tock()` 不要调用 `tick()`，否则会错误地触发发声
- 闹钟跨午夜设置：`(index + 1) % 24`
- 直接调用 `playSound()` 不会改变时间；只有 `tick()` 才推进时间

### 做题技巧

- **判断输出题**：先看变量静态类型（能否编译通过），再按动态类型找实际执行的方法版本
- **异常流程题**：先定位 try 块中哪一行抛异常，其后代码不执行、直接跳 catch；catch 的异常类型必须匹配
- **参数校验题**：先列清合法范围（小时 0–23、分钟 0–59、时钟数 1–24、delta ≥ 0），写"非法即抛"的条件
- **字符串解析 HH:MM**：按顺序检查长度（5）、冒号位置（`charAt(2) == ':'`）、数字位数、数值范围；用 `substring` 取数字
- **数组下标与时间的关系**：第 i 个时钟从 i 点整开始（分钟 00）；闹钟在 `(i + 1) % 24` 点
- **边界用例**：00:00、23:59、delta = 0、负 delta、非法小时/分钟、非法下标、0 个或超过 24 个时钟
- **命名/注释题**：类用 PascalCase（名词）、方法/变量用 camelCase（动词/状态）、常量全大写加下划线；注释解释"为什么"而不是复述代码

---
tags: [SOE104, 课程笔记]
week: 08
---

# Week 08 对象进阶与继承

> 本周主题：**More Objects and Inheritance（更多对象与继承）**。前半部分复习 Week 6 的类与对象（实例变量、构造器、`this`、方法重载、静态变量/方法、对象数组等），后半部分学习 Java 的**继承（Inheritance）**：`extends`、`super`、重载 vs 重写（overloading vs overriding）、`@Override` 注解、`final`、多态（polymorphism），并介绍结对编程（Pair Programming）。

---

## 一、讲义部分（Lecture 8）

### 1.1 课程公告与本讲安排

- CW2（小组项目）即将发布，注意查看 Learning Mall。
- 两周前（Week 6）学过的内容：
  - **类与对象（Class and Objects）**：实例变量、构造器、`this`、实例方法、getter、setter、类变量/静态变量、`toString()`、对象数组。
  - **封装（Encapsulation）**：`public` vs `private`。
- 本讲内容：
  - **More Objects**：复习 Week 6、`final` 关键字；
  - **Inheritance（继承）**：`extends`、`super`、重载 vs 重写、注解（annotation）、多态（polymorphism）。

### 1.2 课堂测验 8.1（MeshQuiz）：对象相等性（Object Equality）

- 讨论问题：如何知道两个对象是"相同的"？
- 两个对象"相同"与两个基本类型（`int`、`boolean` 等）"相同"分别意味着什么？
- （这是一个引出"对象相等"概念的讨论题，为后续 `equals()` 方法做铺垫。）

### 1.3 回顾：Java 类（Java Class）

在 Java 中，我们用一个**类（class）**来实现一个类型（如 `Person`）。一个 Java 类由以下部分组成：

- **实例变量（instance variables）**：声明变量的名字和类型；
- **构造器（constructors）**：初始化实例变量；
- **实例方法和静态方法（instance and static methods）**：访问或修改实例变量；
- **测试客户端（test client）**：用 `main` 方法测试类的功能。

### 1.4 贯穿全讲的例子：鬼灭之刃（Demon Slayer: Kimetsu no Yaiba）

- 课堂测验 8.2（Mentimeter 投票）：你最喜欢的鬼灭之刃角色是谁？
  - 灶门炭治郎（Tanjiro Kamado）、灶门祢豆子（Nezuko Kamado）、我妻善逸（Zenitsu Agatsuma）、嘴平伊之助（Inosuke Hashibira）等。
- **鬼杀队（Demon Slayer Corps）**：为保护人类免受鬼的伤害而存在的组织；剑士（swordsmen）是鬼杀队中猎杀鬼的成员。
- 本讲用鬼杀队作为贯穿例子，设计以下类：
  - `Swordsman`：普通剑士；
  - `Successor`：更强的剑士（继子）；
  - `Pillar`：更强的剑士（柱）；
  - `DemonSlayerCorps`：创建/实例化一支剑士队伍（测试客户端）。

### 1.5 回顾：实例变量（Instance Variable）

一个剑士有名字（name），还需要记录他是否存活（alive）以及杀鬼数量（numDemonsKilled）：

```java
public class Swordsman {

    private String name;
    private boolean alive;
    private int numDemonsKilled;

    ...
}
```

### 1.6 课堂测验 8.3（Mentimeter）：构造器的 bug

以下构造器实现有一个 bug，bug 在哪里？（选项 1~4 分别指向代码中的四处）

```java
public class Swordsman {

    private String name;              // 1
    private boolean alive;            // 2
    private int numDemonsKilled;
    public Swordsman(String n) {      // 3
        String name = n;              // 4  ← bug 在这里
        boolean alive = true;
        int numDemonsKilled = 0;
    }
    ...
}
```

**答案分析**：bug 在第 4 行（选项 4）。`String name = n;` 声明了一个与实例变量同名的**局部变量**，它只是把参数 `n` 赋给了这个局部变量，**实例变量 `name` 没有被初始化**（`alive`、`numDemonsKilled` 同理，也都被局部变量遮蔽）。正确写法是用 `this.` 指代实例变量（见下节）。

### 1.7 回顾：构造器（Constructor）

- 用构造器初始化实例变量。
- 当参数名/局部变量名与实例变量同名时，用 `this.` 指代实例变量：

```java
public class Swordsman {

    private String name;              // 实例变量 name 的作用域
    private boolean alive;
    private int numDemonsKilled;

    public Swordsman(String name) {   // 参数 name（局部变量）的作用域
        this.name = name;             // this.name 是实例变量
        alive = true;
        numDemonsKilled = 0;
    }
    ...
}
```

### 1.8 回顾：测试客户端与对象实例化（Test Client, Object Instantiation）

- 用 `main` 方法实现一个简单的测试客户端。
- 用运算符 `new` 调用构造器来**创建（实例化）并初始化**一个新对象（实例），返回一个该类型的对象（一个 `Swordsman` 对象）：

```java
public class Swordsman {

    private String name;
    private boolean alive;
    private int numDemonsKilled;

    public Swordsman(String name) {
        this.name = name;
        alive = true;
        numDemonsKilled = 0;
    }
    ...
}

public class DemonSlayerCorps {

    ...
    public static void main(String[] args) {
        Swordsman tanjiro = new Swordsman("Tanjiro");
    }
}
```

### 1.9 回顾：引用类型（Reference Type）

- 变量 `tanjiro` **引用/指向**一个 `Swordsman` 对象/实例（变量中存的是对象的引用，而不是对象本身）。

### 1.10 回顾：private

- 把实例变量设为 `private` 后，客户端类（如 `DemonSlayerCorps`）**不能直接访问或修改**它们的值：

```java
public class Swordsman {
    private String name;
    ...
}

public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        Swordsman tanjiro = new Swordsman("Tanjiro");
        tanjiro.name = "Inosuke"; // compile error（编译错误）
    }
}
```

### 1.11 回顾：toString() 方法

- `toString()` 返回该对象的一个字符串表示：

```java
public class Swordsman {
    ...
    public String toString() {
        String alive;
        if (this.alive) alive = "alive";
        else            alive = "dead";
        return "Swordsman " + name + " is " + alive +
               " and has killed " + numDemonsKilled + " demons";
    }
}
```

- 它使对象可以被打印：`System.out.println(tanjiro)` 会**自动调用** `tanjiro.toString()`。

### 1.12 回顾：Getter 和 Setter

- **Getter / Accessor（访问器）**：返回实例变量的值；
- **Setter / Mutator（修改器）**：把实例变量设为新值；

```java
public class Swordsman {
    private String name;
    ...
    public String getName() {
        return name;
    }

    public void setName(String newName) {
        name = newName;
    }
    ...        // 记得给其它实例变量也添加 getter！
}
```

### 1.13 回顾：实例方法（Instance Method）

- 实例方法对该实例的实例变量进行操作；实例方法是在**某个对象上**被调用的：

```java
public class Swordsman {
    private int numDemonsKilled;
    ...
    public void killsDemon() {   // killsDemon 有一个输入：this 对象
        numDemonsKilled++;
    }
}

public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        Swordsman tanjiro = new Swordsman("Tanjiro");
        tanjiro.killsDemon();
        System.out.println(tanjiro);
    }
}
```

### 1.14 回顾：方法重载（Method Overloading）

- **方法重载**：同名方法、不同签名（signature）——方法名相同，参数个数或类型不同：

```java
public class Swordsman {
    private int numDemonsKilled;
    ...
    public void killsDemon() {             // 两个输入：this 对象 + int 参数
        numDemonsKilled++;
    }

    public void killsDemon(int demonsKilled) {
        numDemonsKilled += demonsKilled;
    }
    ...
}
```

### 1.15 回顾：构造器重载（Constructor Overloading）

- **构造器重载**：同名（与类同名）、不同签名；可以用 `this()` 调用本类的其它构造器：

```java
public class Swordsman {
    public Swordsman(String name) {
        this.name = name;
        alive = true;
        numDemonsKilled = 0;
    }
    public Swordsman(String name, int numDemonsKilled) {
        this(name);                              // 调用上面的构造器
        this.numDemonsKilled = numDemonsKilled;
    }
    public Swordsman() {                         // 无参数的空构造器
        this("Nameless");
    }
}
```

### 1.16 回顾：静态方法（Static Method / Function）

- 静态方法和实例方法一样可以访问和修改实例变量；
- 但**静态方法不一定在某个对象上调用**（可以通过类名调用）：

```java
public static boolean sameNumDemonsKilled(Swordsman s1, Swordsman s2) {
    return s1.numDemonsKilled == s2.numDemonsKilled;
}

public static void main(String[] args) {
    Swordsman tanjiro = new Swordsman("Tanjiro");
    tanjiro.killsDemon();

    Swordsman zenitsu = new Swordsman("Zenitsu", 1);

    boolean sameKills = Swordsman.sameNumDemonsKilled(tanjiro, zenitsu);
    System.out.println(sameKills);
}
```

### 1.17 回顾：类变量 / 静态变量（Class Variable / Static Variable）

- 实例变量是**每个实例各有一份**；而类变量**只有一份，被所有实例共享**：

```java
public class Swordsman {
    private String name;
    private boolean alive;
    private int numDemonsKilled;
    private static int numSwordsman = 0;   // 在类中初始化：最初有 0 个剑士

    public Swordsman(String name) {
        this.name = name;
        alive = true;
        numDemonsKilled = 0;
        numSwordsman++;                    // 每创建一个新剑士对象就加一
    }
}
```

### 1.18 回顾：访问类变量

- 访问类变量既可以用**静态方法**，也可以用**实例方法**：

```java
public class Swordsman {
    ...
    public static int getNumSwordsman() {
        return numSwordsman;
    }

    public int getNumSwordsmanInst() {
        return numSwordsman;
    }
}

public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        ...
        System.out.println(Swordsman.getNumSwordsman());   // 通过类名调用静态方法
        System.out.println(tanjiro.getNumSwordsmanInst()); // 通过对象调用实例方法
    }
}
```

### 1.19 回顾：对象数组（Array of Objects）

- 和 `int`、`String` 一样，可以创建 `Swordsman` 对象数组：

```java
public class DemonSlayerCorps {

    public static void main(String[] args) {
        Swordsman[] swordsmanTroop = new Swordsman[2];
        swordsmanTroop[0] = new Swordsman("Tanjiro");
        swordsmanTroop[1] = new Swordsman("Zenitsu", 1);

        for (int i = 0; i < swordsmanTroop.length; i++) {
            System.out.println(swordsmanTroop[i]);
        }
    }
}
```

### 1.20 第二部分：继承（Inheritance）

- Java 的另一个 OOP 特性：**继承（inheritance）/ 子类化（subclassing）**。
- 思想：定义一个新类（**子类 subclass / 子类 child class**），从另一个类（**超类 superclass / 父类 parent class**）继承**实例变量（属性、状态）**和**实例方法（操作、行为）**——从而实现**代码复用（code reuse）**。
- 此外，本周还学习如何让子类**重定义/重写（override）**超类中的某些方法。

### 1.21 柱（Pillars）

- 柱是鬼杀队中最强大的剑士。共有九种柱：
  - 岩柱（Stone）、炎柱（Flame）、音柱（Sound）、霞柱（Mist）、水柱（Water）、蛇柱（Serpent）、恋柱（Love）、虫柱（Insect）、风柱（Wind）。
- 本讲将用**继承**来实现 `Pillar` 对象。

### 1.22 子类与超类（Subclass and Superclass）

- 因为**柱是一种剑士（a Pillar is a Swordsman）**，柱拥有剑士的全部属性，能做剑士能做的一切（甚至更多）。
- 与其把 `Swordsman` 的代码全部复制到 `Pillar` 类，不如让 `Pillar` 类 **extends** `Swordsman` 类：

```java
public class Pillar extends Swordsman {

}
```

- 术语：`Pillar` 是 `Swordsman` 的**子类**，`Swordsman` 是 `Pillar` 的**超类**；也可以说 `Pillar` 是 `Swordsman` 的子类（child class），`Swordsman` 是 `Pillar` 的父类（parent class）。
- **单继承**：在 Java 中，一个类只能是一个超类的子类（只能继承一个超类），但一个超类可以被多个子类继承（extend）。

### 1.23 子类构造器与 super()

- 子类继承超类的**所有**实例变量；
- 但是子类**不能直接初始化**超类中声明为 `private` 的继承实例变量；
- 用 `super()` 调用**超类的构造器**并传入初始值：

```java
public class Pillar extends Swordsman {

    public Pillar(String name) {
        super(name);
    }
}

public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro");
    }
}
```

### 1.24 继承的方法（Inherited Methods）

- 可以在超类的实例上调用继承来的 `public` 方法：

```java
public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro");
        System.out.println(kyojuro.getName());   // 继承自 Swordsman
        System.out.println(kyojuro);             // 继承的 toString()
    }
}
```

### 1.25 重载构造器（Overloading Constructor）

- 可以重载构造器：让新的构造器与**超类中被重载的构造器**相匹配：

```java
public class Pillar extends Swordsman {
    public Pillar(String name) {
        super(name);
    }

    public Pillar(String name, int numDemonsKilled) {
        super(name, numDemonsKilled);
    }
}

public class DemonSlayerCorps {
    ...
    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro", 1000);
    }
}
```

### 1.26 新增实例变量（Add instance variables）

- 子类可以引入新的实例变量：

```java
public class Pillar extends Swordsman {
    private String type;

    public Pillar(String name, String type) {
        super(name);
        this.type = type;
    }

    public Pillar(String name, int numDemonsKilled, String type) {
        super(name, numDemonsKilled);
        this.type = type;
    }
}

public class DemonSlayerCorps {
    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro", 1000, "Fire");
    }
}
```

### 1.27 新增实例方法（Add instance methods）

- 子类可以引入新的实例方法：

```java
public class Pillar extends Swordsman {
    private String type;
    ...
    public String getType() {
        return type;
    }
    ...
}
```

### 1.28 final 实例变量（Final Instance Variable）

- 如果某个实例变量在初始化之后**永远不会再改变**，可以把它声明为 `final`：

```java
public class Pillar extends Swordsman {

    private final String type;

    public Pillar(String name, String type) {
        super(name);
        this.type = type;
    }
    ...        // 任何修改 type 的尝试都会产生编译错误！
}
```

- 对于将来可能改变的实例变量（如 `numDemonsKilled`），**不要**声明为 `final`。

### 1.29 常量（Constant）

- 定义**常量**使用关键字 `static final`：

```java
public class Swordsman {

    private int healthPoint;

    public static final int MAX_HP = 100;

    public Swordsman(String name) {
        this.name = name;
        alive = true;
        numDemonsKilled = 0;
        numSwordsman++;
        healthPoint = MAX_HP;    // 把常量当作值来使用
    }
}
```

### 1.30 在子类中重定义超类方法（Redefining Superclass Method in Subclass）

- 假设剑士的攻击力按公式计算：

  ```
  attackDamage = 10 + 5 * numDemonsKilled
  ```

- 在 `Swordsman` 类中添加一个实例方法：

```java
public class Swordsman {
    public int attackDamage() {
        return 10 + 5 * numDemonsKilled;
    }
}
```

- 但是柱比普通剑士强得多，柱的攻击力是：

  ```
  attackDamage = 1000 + 100 * numDemonsKilled
  ```

- 因此需要在 `Pillar` 类中**重定义（redefine）** `attackDamage()` 方法！

### 1.31 重写方法（Overriding Method）

- 在 `Pillar` 类中，用**相同签名（same signature）**重定义继承自 `Swordsman` 的 `attackDamage()` 方法：

```java
public class Swordsman {
    public int attackDamage() {
        return 10 + 5 * numDemonsKilled;
    }
}

public class Pillar extends Swordsman {
    public int attackDamage() {
        return 1000 + 100 * getNumDemonsKilled();
    }
}
```

- 这叫做**重写（overriding）超类方法**。
- 注意：`numDemonsKilled` 在 `Swordsman` 中是 `private`，子类通过继承的 `getNumDemonsKilled()` getter 读取。

### 1.32 重载 vs 重写（Overloading vs Overriding）

- **Overloading（重载）**：在**同一个类**中，方法名相同、**签名不同**（参数个数或类型不同）。
- **Overriding（重写）**：在**子类**中，方法**签名相同**。

```java
public class Swordsman {
    public int attackDamage() {
        return 10 + 5 * numDemonsKilled;
    }
}

public class Pillar extends Swordsman {
    public int attackDamage() {                     // 重写：与超类方法签名相同
        return 1000 + 100 * getNumDemonsKilled();
    }
}
```

### 1.33 课堂测验 8.4（Mentimeter）：重写方法

- 写出下面的方法后，输出是什么？（选项：1、15、1000、1100）

```java
public class Pillar extends Swordsman {
    ...
    public int attackDammage() {                    // 注意拼写：attackDammage
        return 1000 + 100 * getNumDemonsKilled();
    }
}

public class DemonSlayerCorps {
    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro", 1, "Fire");
        System.out.println(kyojuro.attackDamage());
    }
}
```

**答案分析**：方法名拼写错误（`attackDammage` ≠ `attackDamage`），所以这个方法**并没有重写**超类方法，而只是新增了一个（无用的）方法。`kyojuro.attackDamage()` 调用的是**继承自 Swordsman** 的方法：`10 + 5 * 1 = 15`。**答案是 15**。这正是下一节 `@Override` 注解要防止的错误。

### 1.34 @Override 注解（Annotation）

- 可以在重写的方法之前加上注解：

```java
public class Pillar extends Swordsman {
    @Override
    public int attackDamage() {
        return 1000 + 100 * getNumDemonsKilled();
    }
}
```

- 目的：
  - 如果犯了错误，例如**方法名或参数拼写错误**，会得到**编译错误**；
  - 没有注解时，本意是重写，却可能因为拼写错误而变成**重载**超类方法或**引入了一个新方法**，编译器不会报错。

### 1.35 调用被重写的方法（Calling Overridden Method）

- 假设柱的攻击力是：

  ```
  attackDamage = 1000 + 100 ×（作为普通剑士的 attackDamage）
  ```

- 可以用 `super.` 调用超类 `Swordsman` 中被重写的 `attackDamage()` 方法：

```java
public class Pillar extends Swordsman {
    @Override
    public int attackDamage() {
        return 1000 + 100 * super.attackDamage();
    }
}
```

- 如果不写 `super.`，方法会**递归调用自身**（递归将在 Week 12 讨论）。

### 1.36 重写 toString()

- 其实我们一直在做重写：编写 `toString()` 方法就是**重写了 Object 类的 toString() 方法**：

```java
public class Swordsman {
    @Override
    public String toString() {
        String alive;                       // 局部变量 alive
        if (this.alive) alive = "alive";
        else            alive = "dead";
        return "Swordsman " + name + " is " + alive +
               " and has killed " + numDemonsKilled + " demons";
    }
}
```

- 在 Java 中，**每个类都是 Object 类的子类**。

### 1.37 final 实例方法（Final Instance Method）

- 如果声明一个实例方法为 `final`，它**不能被重写**：

```java
public class Swordsman {
    public final int attackDamage() {
        return 10 + 5 * numDemonsKilled;
    }
}

public class Pillar extends Swordsman {
    public int attackDamage() {             // 编译错误！
        return 1000 + 100 * getNumDemonsKilled();
    }
}
```

- `Pillar` 中的 `attackDamage()` 无法重写 `Swordsman` 中的 `attackDamage()`（被重写的方法是 `final` 的）。

### 1.38 Java 的 Object 超类

- 因为每个类都是 `java.lang.Object` 类的子类，所以每个类都继承其方法：
  - **toString() 方法**：本课程已学过；
  - **equals() 方法**：将在 Advanced OOP 课程中学习。

### 1.39 在 Pillar 中重写 toString()

- 可以重写 `Swordsman` 的 `toString()`，得到对 `Pillar` 对象/实例更好的描述：

```java
public class Pillar extends Swordsman {
    @Override
    public String toString() {
        return type + " Pillar " + getName() + " has killed " +
               getNumDemonsKilled() + " demons";
    }
}

public class DemonSlayerCorps {

    public static void main(String[] args) {
        Pillar kyojuro = new Pillar("Kyojuro", 1000, "Fire");
        System.out.println(kyojuro);
    }
}
```

### 1.40 子类与超类之间的转换（1）

- 有时我们想把子类类型转换为超类类型。
- `Pillar` 类继承 `Swordsman` 类，一个 `Pillar` 对象是一个 `Swordsman` 对象的（特殊情况）；
- 因此，一个 `Pillar` 对象的引用可以转换为 `Swordsman` 引用（**向上转型，隐式转换，不需要强制类型转换**）：

```java
public class DemonSlayerCorps {

    public static void main(String[] args) {
        Swordsman kyojuro = new Pillar("Kyojuro", 1000, "Fire");
    }
}
```

### 1.41 子类与超类之间的转换（2）

- 但是，此时**只能调用超类 `Swordsman` 的方法**；
- 调用 `Pillar`（子类）独有的方法 `getType()` 会导致**编译错误**：

```java
public class DemonSlayerCorps {

    public static void main(String[] args) {
        Swordsman kyojuro = new Pillar("Kyojuro", 1000, "Fire");
        System.out.println(kyojuro.getType());   // compile error（编译错误）
        System.out.println(kyojuro);             // OK
    }
}
```

- 不过可以调用 `toString()` 方法——实际执行的正是 `Pillar` 中**重写过的**版本。

### 1.42 多态（Polymorphism）(1)

- 更进一步：实际被调用的就是 `Pillar` 重写的 `toString()`（覆盖了 `Swordsman` 中的版本）：

```java
public class DemonSlayerCorps {

    public static void main(String[] args) {
        Swordsman kyojuro = new Pillar("Kyojuro", 10000, "Fire");
        System.out.println(kyojuro);
    }
}
```

- 当 `Swordsman` 有很多子类都重写了同一个方法（如 `toString()`）时这非常有用：**同样的调用，各自执行各自重写的版本**。
- 人们把这种 OOP 特性称为**多态（polymorphism）**：**超类变量调用的是各个具体子类中重写的方法**。

### 1.43 多态 (2)：Successor 类

- **Successor（继子）**是被指定为某位柱的弟子的、天赋异禀的剑士：

```java
public class Successor extends Swordsman {
    private String apprenticedTo;
    public Successor(String name, String apprenticedTo) {
        super(name);
        this.apprenticedTo = apprenticedTo;
    }
    @Override
    public String toString() {
        return "Successor " + getName() + " apprenticed to " + apprenticedTo +
               " has killed " + getNumDemonsKilled() + " demons";
    }
}
```

### 1.44 多态 (3)：Swordsman 对象数组

- 现在可以有一个 `Swordsman` 对象数组，其中每个元素都按各自类型正确打印：

```java
public class DemonSlayerCorps {

    public static void main(String[] args) {
        Swordsman[] swordsmanTroop = new Swordsman[3];
        swordsmanTroop[0] = new Swordsman("Tanjiro");
        swordsmanTroop[1] = new Pillar("Kyojuro", 10000, "Fire");
        swordsmanTroop[2] = new Successor("Kanao", "Shinobu");

        for (int i = 0; i < swordsmanTroop.length; i++) {
            System.out.println(swordsmanTroop[i]);
        }
    }
}
```

### 1.45 课堂测验 8.5（MeshQuiz）：类与子类

- 讨论问题：为什么把 `Pillar` 做成 `Swordsman` 的子类，而不是写两个相互独立的类？两者之间应该存在什么关系，这样设计才有意义？
- （核心是 **is-a 关系**：柱"是一种"剑士，因此适合继承。）

### 1.46 结对编程（Pair Programming）

- 什么是结对编程？
  - **Driver（驾驶员）**：设计并编写代码；
  - **Observer/Navigator（观察者/领航员）**：审查代码并提出改进建议。
  - 可以在本周的实验（lab）中练习结对编程！
- 结对编程不仅能提高代码质量，还能：
  - **增强学习（enhances learning）**：通过实时讨论、辩论和接收讲解学得更快，有助于澄清疑问、更有效地理解复杂的编程概念；
  - **知识共享（knowledge sharing）**：从搭档的经验中学习；一起合作能接触到不同的问题解决方法、编码技巧和最佳实践；
  - **解决问题的能力、团队合作和沟通能力（problem-solving, teamwork and communication skills）**。

### 1.47 有效的结对编程（Effective Pair Programming）

- **有效沟通（Effective Communication）**：鼓励开放对话，让双方都能自在地表达想法、提出问题；编程时解释自己的思路，讨论可能的解决方案；
- **定期交换角色（Switch Roles Regularly）**：实验期间至少分别做一次 driver 和 observer；
- **保持专注（Stay Focused）**：会话期间避免分心，专注于手头任务；
- **善用休息（Utilize Breaks）**：需要时短暂休息，恢复精力；
- **设定目标（Set Goals）**：概述每次会话要达成的目标，明确定义任务与目标，保持方向感和目的性；
- **耐心与尊重（Be Patient and Respectful）**：初学者可能有不同的节奏或学习风格，要耐心、尊重彼此的想法和方法，营造积极支持的氛围；
- **反馈与学习（Feedback and Learning）**：会话结束后提供建设性反馈，讨论哪些做得好、哪些可以改进，鼓励互相学习彼此的长处和短处。

### 1.48 本讲总结

在本讲中你学到了：

- 利用继承（inheritance）并创建子类；
- 类与其超类之间的关系；
- 区分方法的重载（overloading）与重写（overriding）；
- 用多态（polymorphism）在超类对象数组上调用重写的子类方法；
- 结对编程（pair programming）。

---

## 二、实验部分（Lab 8: More Objects and Inheritance）

### 2.1 准备工作：Clock + Getters

- 在 Week 8 的练习中，我们将**子类化（subclass）Week 6 的 Clock 类**；
- 但必须先在 Clock 中加入这些 **getter**（如 `getHours()`、`getMinutes()` 等）；
- 提示：**先用 Week 6 的代码补全 `Clock.java`**，再添加 getter。

### 2.2 闹钟（Alarm Clock）

- `AlarmClock` 是 `Clock` 的**子类**：
  - 仍然可以使用继承来的方法，如 `toString()`；
- 新增能力：设定一个闹钟，在指定时间提醒你：
  - 使用默认的或自定义的提示音；
  - 通过**重写 Clock 的 `tick()` 方法**实现。

#### 练习 8.1：AlarmClock 构造器 1

- 完成 `AlarmClock` 类的**第一个构造器**。
- 它接收四个参数：`h`、`m`、`alarmHours`、`alarmMinutes`：
  - 创建一个初始时间为 `h` 时 `m` 分的 `AlarmClock` 对象；
  - 在 `alarmHours` 时 `alarmMinutes` 分响起闹钟，使用默认声音 **"Beep beep beep beep!"**。
- 测试用例：

```java
AlarmClock ac1 = new AlarmClock(5, 58, 6, 0);
ac1.tick();                  // （无输出）
ac1.tick();                  // → Beep beep beep beep!
System.out.println(ac1);     // → 06:00
```

- 关键写法：新增实例变量 `alarmHours`、`alarmMinutes` 和 `alarmSound`（默认值为 `"Beep beep beep beep!"`），构造器第一句调用 `super(h, m)` 初始化继承来的时间。

#### 练习 8.2：AlarmClock 构造器 2

- 完成**第二个构造器**，它**重载**第一个构造器，接收五个参数：`h`、`m`、`alarmHours`、`alarmMinutes` 和 `alarmSound`：
  - 创建初始时间为 `h` 时 `m` 分的对象；
  - 在 `alarmHours` 时 `alarmMinutes` 分响铃，声音设为 `alarmSound`。
- 测试用例：

```java
AlarmClock ac2 = new AlarmClock(14, 29, 14, 30, "Wake Up! The Hero! Kamen Rider!");
ac2.tick();                  // → Wake Up! The Hero! Kamen Rider!
```

- 关键写法：构造器**重载**；可以用 `this(h, m, alarmHours, alarmMinutes)` 复用第一个构造器，再设置 `this.alarmSound = alarmSound`。

#### 练习 8.3：AlarmClock 的 tick()

- 完成 `AlarmClock` 类的方法 `tick`：
  - 它**重写（override）** `Clock` 的 `tick`，给这个闹钟的时间加 1 分钟；
  - 此外，在指定时间**响起（打印）闹钟**。
- 测试用例（同 8.1、8.2）：

```java
AlarmClock ac1 = new AlarmClock(5, 58, 6, 0);
ac1.tick();
ac1.tick();                  // → Beep beep beep beep!
System.out.println(ac1);     // → 06:00
AlarmClock ac2 = new AlarmClock(14, 29, 14, 30, "Wake Up! The Hero! Kamen Rider!");
ac2.tick();                  // → Wake Up! The Hero! Kamen Rider!
```

- 关键写法（示意，getter 名字以你的 `Clock.java` 为准）：

```java
@Override
public void tick() {
    super.tick();          // 先调用继承的方法，让时间走 1 分钟
    if (getHours() == alarmHours && getMinutes() == alarmMinutes) {
        System.out.println(alarmSound);
    }
}
```

- 要点：`super.tick()` 复用父类"走一分钟"的逻辑；**先走时、后判断**是否到达闹钟时间（所以 5:58 走两次后 6:00 才响）。

### 2.3 布谷鸟钟（Cuckoo Clock）

- `CuckooClock` 是 `Clock` 的**子类**：
  - 仍然可以使用继承来的方法，如 `toString()`；
- 新增能力：**在每个整点（start of every hour）打印 "Cuckoo!"**，打印次数等于当前小时数；无论是上午还是下午，次数不变。

#### 练习 8.4：CuckooClock 构造器

- 完成 `CuckooClock` 类的构造器：
  - 接收两个参数 `h` 和 `m`；
  - 创建一个初始时间为 `h` 时 `m` 分的 `CuckooClock` 对象。
- 测试用例：

```java
CuckooClock cc1 = new CuckooClock(0, 58);
cc1.tick();                  // →（无输出）
cc1.tick();                  // → Cuckoo!
System.out.println(cc1);     // → 01:00
CuckooClock cc2 = new CuckooClock(13, 59);
cc2.tick();                  // → Cuckoo!
                             //    Cuckoo!
```

#### 练习 8.5：CuckooClock 的 tick()

- 完成方法 `tick`：
  - 它**重写** `Clock` 的 `tick`，给布谷鸟钟的时间加 1 分钟；
  - 此外，在每小时开始时打印 "Cuckoo!"：
    - 每小时打印一次（每个小时数对应一次）；
    - 是上午还是下午不影响打印次数。
- 测试用例同 8.4。
- 关键写法（示意）：

```java
@Override
public void tick() {
    super.tick();
    if (getMinutes() == 0) {          // 整点（每小时的开始）
        for (int i = 0; i < <当前小时数>; i++) {
            System.out.println("Cuckoo!");
        }
    }
}
```

- 要点：
  - 整点判断：走完 1 分钟后 `getMinutes() == 0`；
  - 由测试用例推断：**报时次数按"当前小时数"计算，13:59 → 14:00 时只打印两次**，即小时数按 12 小时制取值（14 时 → 2；1:00 时打印 1 次）；上午/下午不改变次数（2 点和 14 点都报 2 次）。若你的 `Clock` 内部按 24 小时制存小时，需自行换算（如 `hours % 12`），并注意 0 点/12 点的情况。

### 2.4 万圣节钟（Halloween Clock）

- `HalloweenClock` 是 `Clock` 的**子类**：
  - 仍然可以使用继承来的方法，如 `toString()`；
- 新增能力：当**当前所有的 HalloweenClock 实例**累计 tick 了**三次**时，**最新 tick 的那个对象**还会打印 "Halloween!"。

#### 练习 8.6：HalloweenClock 构造器

- 完成构造器：
  - 接收两个参数 `h` 和 `m`；
  - 创建初始时间为 `h` 时 `m` 分的 `HalloweenClock` 对象。
- 测试用例：

```java
HalloweenClock hc1 = new HalloweenClock(1, 0);
HalloweenClock hc2 = new HalloweenClock(2, 0);
hc1.tick();
hc2.tick();
hc2.tick();                  // → Halloween!
HalloweenClock hc3 = new HalloweenClock(3, 30);
hc1.tick();
hc2.tick();
hc3.tick();                  // → Halloween!
System.out.println(hc3);     // → 03:31
```

#### 练习 8.7：HalloweenClock 的 tick()

- 完成方法 `tick`：
  - 它**重写** `Clock` 的 `tick`，给万圣节钟的时间加 1 分钟；
  - 并且如果任何 HalloweenClock 累计 tick 了三次，就打印 "Halloween!"。
- 测试用例同 8.6。
- 关键写法（示意）：

```java
private static int numTicks = 0;   // 类变量：所有实例共享

@Override
public void tick() {
    super.tick();
    numTicks++;
    if (numTicks % 3 == 0) {
        System.out.println("Halloween!");
    }
}
```

- 要点：
  - 计数器**必须是 `static`（类变量）**——所有实例共享一份，跨对象累计（呼应讲义的静态变量内容）；若用实例变量，每个对象各自计数，永远到不了 3；
  - 打印发生在**达到第 3、6、9…次的那一次 tick**（即"最新 tick 的对象"打印）；
  - 别忘记 `super.tick()` 让时间照常走（测试里 `hc3` 从 3:30 走一次变成 03:31）。

### 2.5 Lab 8 Challenge：扩展 Counter 类

- 题目提供一个已有类 `Counter`（在 `Counter.java` 中），表示一个简单计数器。
- `Counter` 的实例变量：
  - `name`：计数器名字（`String`）；
  - `value`：始终 `>= 0` 的值（`int`）。
- `Counter` 的行为（实例方法）：
  - `increment()`：把计数器的值加 1；
  - `reset()`：把计数器的值重置为 0；
  - `toString()`：返回计数器的字符串表示。
- **任务**：创建一个新子类 `BoundedCounter`，阻止 `value` 超过最大上限。

#### 要求（Requirements）

- 类声明：`public class BoundedCounter extends Counter`
- 新实例变量：`private int max;`
- **无参构造器**：调用 `super()` 并设置 `max = 10`。
- **完整构造器** `public BoundedCounter(String name, int initialValue, int max)`：
  - 调用 `super(name, initialValue)`；
  - 若 `max < 0`，把 `this.max` 设为 `0`；
  - 若初始值大于 `max`，存两者中较小的那个（`value` 在 `Counter` 中是 `private`，不能直接访问——在构造器内使用 `Counter` 提供的公开方法处理）。
- 新方法：
  - `public int getMax()`：`max` 的 getter；
  - `public boolean isAtMax()`：当计数器的值等于 `max` 时返回 `true`。
- **重写 `increment()`**：当计数器的值达到 `max` 后就不再增加。
- **重写 `toString()`**：返回如下格式的字符串：

  ```
  BoundedCounter(name="Study reps", value=5, max=10)
  ```

#### 示例测试用例

```java
BoundedCounter a = new BoundedCounter();
System.out.println(a);             // BoundedCounter(name="untitled", value=0, max=10)
a.increment();
System.out.println(a.getValue());  // 1
System.out.println(a.isAtMax());   // false

BoundedCounter b = new BoundedCounter("Study reps", 12, 10);
System.out.println(b);             // BoundedCounter(name="Study reps", value=10, max=10)
b.increment();                     // stays 10（仍为 10）
System.out.println(b.getValue());  // 10
System.out.println(b.isAtMax());   // true
```

- 关键写法要点（示意）：

```java
@Override
public void increment() {
    if (!isAtMax()) {            // 或 if (getValue() < max)
        super.increment();       // 复用父类"加 1"的逻辑
    }
}
```

- 构造器里处理"初始值超过 max"时，用 `Counter` 公开的方法（如 `reset()`、`increment()` 或提供的 setter/getter，以实际 `Counter.java` 为准）把值降到 `max`。
- 注意默认对象 `a` 的 `name` 是 `"untitled"`（由 `Counter` 的无参构造器 `super()` 决定）。
- 鼓励在完成本周 Challenge 时尝试**结对编程**（Driver 写代码，Observer/Navigator 审查提建议）。
- 完成 Lab 8 Challenge 并经 TA 检查后才能离开实验室；若提前完成，可继续做其它在线练习，练习用测试验证代码的技能。

### 2.6 实验涉及知识点小结

- **继承**：`class AlarmClock extends Clock`（`CuckooClock`、`HalloweenClock`、`BoundedCounter` 同理）；
- **`super()` 与 `super.tick()`**：调用父类构造器 / 复用被重写的父类方法；
- **方法重写 + `@Override`**：所有子类都重写 `tick()`（`BoundedCounter` 还重写 `increment()`、`toString()`）；
- **构造器重载**：`AlarmClock` 两个构造器；`BoundedCounter` 无参/完整构造器；
- **静态变量跨实例共享**：`HalloweenClock` 的累计 tick 计数器；
- **getter**：先给 Week 6 的 `Clock` 补全 getter，子类通过 getter 读取继承的 `private` 状态；
- **多态**：`Clock` 类型的引用可以指向其任意子类对象，调用时执行子类重写的 `tick()`/`toString()`。

---

## 三、练习 / 考试要点

### 3.1 常见考点

1. **构造器里的局部变量遮蔽（Quiz 8.3 型题目）**：参数/局部变量与实例变量同名时，必须用 `this.` 指代实例变量；在构造器内写 `String name = n;` 只是声明了局部变量，实例变量不会被初始化。
2. **重载 vs 重写**：
   - 重载（overloading）：**同一类中**方法名相同、**参数个数或类型不同**；
   - 重写（overriding）：**子类中**方法**签名完全相同**（方法名 + 参数列表）；
   - 判断步骤：先看是否跨类，再看签名是否相同。
3. **`@Override` 注解的作用**：加了注解后，若方法名或参数拼错（签名不一致）会**编译报错**；不加注解则可能悄悄变成重载或新方法（Quiz 8.4：`attackDammage` 拼错 → 调用的是父类方法，输出 `10 + 5*1 = 15`）。
4. **`super` 的两种用法**：
   - `super(...)`：调用超类构造器，必须是子类构造器的**第一条语句**；
   - `super.method()`：调用超类中被重写的方法（如 `super.attackDamage()`、`super.tick()`）；不加 `super.` 会递归调用自己。
5. **private 与继承**：子类继承了超类的 `private` 实例变量，但**不能直接访问/初始化**它们——必须通过 `super(...)` 初始化、通过继承的 public getter（如 `getNumDemonsKilled()`）读取。
6. **`final` 的三个用途**：
   - `final` 实例变量：初始化后不可再修改（如 `private final String type;`）；
   - `final` 方法：不可被重写（子类重写会编译错误）；
   - `static final`：定义常量（如 `MAX_HP`，命名习惯全大写）。
7. **单继承**：一个类只能 `extends` 一个超类；一个超类可以被多个子类继承。
8. **Object 超类**：Java 中**每个类都是 `Object` 的子类**；写 `toString()` 就是在重写 `Object.toString()`；`equals()` 以后（Advanced OOP）再学。
9. **向上转型与多态**：
   - `Swordsman s = new Pillar(...)` 合法（子类引用可隐式转换为超类引用）；
   - 此时 `s` 只能调用 `Swordsman` 中定义的方法；调用子类独有方法（如 `s.getType()`）是**编译错误**；
   - 但实际执行的是**子类重写的版本**（动态绑定）：`System.out.println(s)` 打印的是 `Pillar` 的 `toString()`；
   - 超类对象数组（`Swordsman[]`）里混放子类对象，遍历打印时各按各的 `toString()` —— 多态的核心考点。
10. **static 变量跨实例共享**：需要跨对象累计状态（如 `HalloweenClock` 的 tick 次数）必须用 `static` 变量；实例变量每个对象各一份。
11. **对象数组**：`new Swordsman[3]` 只创建存放引用的数组，元素初始为 `null`，必须逐个 `new` 赋值。

### 3.2 易错点

- 构造器里写 `String name = n;` 而不是 `this.name = n;`（局部变量遮蔽）；
- 忘记 `super(...)` 必须是构造器的第一条语句；
- 子类构造器若不显式调用 `super(...)`，编译器会自动插入**无参**的 `super()`；此时若超类**没有无参构造器**，会编译错误（做题时注意超类是否只有带参构造器）；
- 把重载和重写弄混：拼错方法名后以为重写了，其实只是新增了一个方法；
- 忘记给重写的方法加 `@Override`，导致拼写错误无法被编译器发现；
- 重写 `tick()` 时忘记 `super.tick()` → 时间根本不走，闹钟永远不会响；
- 闹钟判断顺序错误：应该**先走时（super.tick()）再判断**是否到达闹钟时间；
- `HalloweenClock` 的计数器写成实例变量 → 每个对象单独计数，永远无法触发 "Halloween!"；
- `CuckooClock`：整点判断用 `getMinutes() == 0`（走完后再判断）；报时次数按小时数（由测试用例推断按 12 小时制，14:00 → 2 次），注意 0 点/12 点的边界处理；
- `BoundedCounter`：忘记处理 `max < 0`（置 0）或初始值大于 `max`（取较小值）；`increment()` 到 `max` 后必须停止（用 `if (!isAtMax()) super.increment();`）；`isAtMax()` 用 `==` 比较当前值与 `max`；`value` 是 `private`，子类只能通过父类公开方法访问。

### 3.3 做题技巧

- **输出题**：顺着构造器 `super(...)` 链确定对象的完整状态（时间、杀鬼数、type 等），再根据**对象的动态类型**找真正执行的方法（先子类后超类）。
- **找错题**：以下情况都是**编译错误**——直接访问 `private` 字段、修改 `final` 变量、重写 `final` 方法、超类引用调用子类独有方法、`super()` 不在构造器首行。
- **验证方法**：按讲义的测试用例逐条核对（先构造 → 再 `tick()` → 再打印），输出顺序和格式（如 `06:00` 两位补零、`Cuckoo!` 换行、`Halloween!` 只在第 3 的倍数次出现）都要一致。
- **判断多态调用结果**：变量声明类型决定"能不能调用"，对象实际类型决定"调用哪个版本"。

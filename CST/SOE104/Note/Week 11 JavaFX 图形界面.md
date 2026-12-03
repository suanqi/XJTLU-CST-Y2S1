---
tags: [SOE104, 课程笔记]
week: 11
---

# Week 11 JavaFX 图形界面

## 一、本周导览

- 上周内容回顾：File（文件）与 Data Structures（数据结构）。
- 本周学习内容：
  - **GUI with JavaFX**（JavaFX 图形界面）
    - 绘制形状（drawing shapes）与创建图形用户界面
    - 属性绑定（property binding）
  - 更重要的是：用 JavaFX 设计并实践 **OOP（面向对象编程）**。

## 二、JavaFX 简介

### 2.1 JavaFX 是什么

- JavaFX 是 Java 的 **GUI 工具包**（GUI = Graphical User Interface，图形用户界面）。
- 在此之前我们写的都是 **TUI**（Text-based User Interface，文本界面）。
- JavaFX 让用 Java 创建桌面应用和游戏变得更加容易。
- **跨平台（Platform-independent）**：可运行于 Windows、Linux、Mac、iOS、Android、Raspberry Pi。

### 2.2 参考来源（考试范围提示）

- 主阅读教材：*Introduction to Java Programming and Data Structure, 12th Edition, Y. Daniel Liang*，**第 14 章 JavaFX Basics**（完整代码与解释请阅读该章）。
- **第 15–16 章仅供自学，期末考试不考**。

### 2.3 JavaFX vs Swing/AWT

- 更早的 Java GUI 类库是 **AWT**（Abstract Windows Toolkit）和 **Swing**：
  - 已被弃用（deprecated），不再更新。
- **JavaFX 是取代它们的新框架**，自 Java 8 起成为标准。
- （讲义此页为 JavaFX 与 Swing 主要差异的对比表格，PDF 提取文本未包含表格内容。）

### 2.4 JavaFX 的优势：清晰的 OOP 分层结构

JavaFX 是 OOP 简单而优秀的应用，分为不同层次：

- **Stage（舞台）**：要显示的顶层容器（top level container）。
  - 一个 JavaFX 应用包含一个或多个 Stage，每个 Stage 对应一个窗口（window）。
- **Scene（场景）**：Scene 对象放置在 Stage 对象中。
  - 每个 Stage 都挂接（attach）一个 Scene。
- **Node（节点）**：Node 对象放置在 Scene 对象中。
  - Node 是可视化组件，例如按钮（button）、图片（image）、面板（pane）和形状（shape）。
  - Node 可以包含其他 Node。
  - 这种嵌套结构称为 **Scene Graph（场景图）**。

> 层次关系：`Application` → `Stage`（窗口）→ `Scene`（场景）→ `Node`（组件）。

## 三、第一个 JavaFX 程序：Hello GUI World!

完整代码：

```java
import javafx.application.Application;
import javafx.stage.Stage;
import javafx.scene.Scene;
import javafx.scene.control.Button;

public class JavaFXTesting extends Application {

    @Override
    public void start(Stage primaryStage) {
        Button helloButton = new Button("Hello World!");
        Scene scene = new Scene(helloButton, 200, 250);
        primaryStage.setTitle("My First JavaFX Program");
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }

}
```

### 3.1 程序要点逐行解析

- **主启动类必须继承 `Application` 类**（`javafx.application.Application`）。
- **实现 `start()` 方法**：
  - `start()` 只接收**一个参数**，类型为 `Stage`。
  - 用 `setTitle(...)` 给 Stage 设置标题。
  - 调用 `show()` 让应用显示在窗口中。**如果不调用 `show()`，则不会打开任何窗口**。
- **`main()` 方法与 `launch(args)`**：
  - 没有 `main` 方法也能启动 JavaFX 应用，但需要它来传递参数；且显式写出更清楚。
  - `launch()` 会自动检测它是从哪个类被调用的，因此**不需要显式告诉它要启动哪个类**。
- **添加 Scene 的步骤**：
  1. 先创建一个 `Button` 对象：`Button helloButton = new Button("Hello World!");`
  2. 再创建 `Scene` 对象，构造器把 Button 作为第一个参数传入，后两个参数是场景的**宽度和高度**：`new Scene(helloButton, 200, 250)`。
  3. 最后把 Scene 加到 Stage 上：`primaryStage.setScene(scene);`

## 四、核心概念详解

### 4.1 Stage（舞台）

- Stage 是 JavaFX 应用的**外框（outer frame）**，通常对应一个窗口。
- 一个 JavaFX 应用可以同时打开**多个窗口**，每个窗口由一个 Stage 对象表示。
- 应用启动时，JVM 会**自动创建一个名为 primary stage（主舞台）的 Stage 对象**。
- 应用还可以根据需要创建额外的 Stage 对象（例如对话框、向导）。

### 4.2 Scene（场景）

- 主类**覆写 `Application` 中定义的 `start` 方法**，在 `start` 中把 Button 等 Node 对象放进 Scene 对象，再把 Scene 对象显示在 Stage 对象上。
- **一个 Stage 同一时刻只能显示一个 Scene**，但可以在运行时更换 Scene（例如一个游戏可以有多个画面/屏幕）。在应用的生命周期中，一个 Stage 可以显示多个 Scene（一次一个，但所有 Scene 都必须事先创建好）。
- Scene 通过构造器 `Scene(node, width, height)` 创建：构造器指定宽、高，并把 node 放入场景中。

### 4.3 Node（节点）

- 挂接在 Scene Graph 上的**所有组件都叫节点（node）**。
- 所有节点都是 JavaFX 类 `javafx.scene.Node` 的子类。
- 节点分两种类型：
  - **分支节点（branch node）**：可以包含其他节点（子节点），也叫**父节点（parent node）**。
  - **叶子节点（leaf node）**：不能再包含其他节点。

### 4.4 Parent、Pane 与 Group

- **Parent**：管理嵌套在它内部的组件的布局（layout）。
- **Pane**：把节点放进 Pane，以设置它们在场景中的位置和大小。
- **Group**：节点的集合（collection）。

### 4.5 Controls（控件）

- 控件是提供 UI 控制功能的 JavaFX 组件，例如按钮（button）、单选按钮（radio button）、表格（table）、树（tree）等。
- 控件要**可见，必须挂接到某个 Scene 对象的 Scene Graph** 上。
- 控件通常嵌套在某个 JavaFX **布局组件（layout component）** 内，由该布局组件管理控件之间的相对布局。
- （讲义该页为控件列表的图示，PDF 提取文本未包含列表内容。）

## 五、布局与坐标系

### 5.1 Button in a Pane

- 把按钮放进 Pane 时，按钮默认被放置在 **Pane 的中心**。

### 5.2 Circle（圆）与窗口缩放

- Circle 默认显示在场景的**中心**，但**窗口缩放（resize）后就不再居中**了。
- 注意：讲义只展示 `start` 方法内的代码/部分代码，**完整代码请查阅主阅读教材（Chapter 14）**。

### 5.3 Java 坐标系

- Java 坐标系以**像素（pixel）**为单位，**原点 (0, 0) 在左上角**。

### 5.4 属性绑定（Property Binding）——缩放时保持居中

- **属性绑定**让**目标对象（target object）绑定到源对象（source object）**上。
- 要让圆心自动跟随缩放：把 `centerX`、`centerY` 分别绑定到 Pane 的 `width/2`、`height/2` 上。
- 讲义该页未给出完整代码，标准写法示意如下（供参考）：

```java
// 把圆心绑定到 pane 的宽/高的一半，缩放时自动居中
circle.centerXProperty().bind(pane.widthProperty().divide(2));
circle.centerYProperty().bind(pane.heightProperty().divide(2));
```

### 5.5 Font、Label 与 StackPane

- **Font** 由名称（name）、字重（weight）、姿态（posture）和字号（size）定义，设置在 **Label** 对象上。
- **StackPane**（堆叠面板）：用于同时容纳一个圆（circle）和一个标签（label），节点堆叠显示。

### 5.6 Image 与 ImageView

- **Image** 类负责**加载图片**；**ImageView** 是用于**显示图片的节点（node）**。
- **HBox**：把所有节点**水平排成一行（one row）** 的面板。

### 5.7 Layout Panes（布局面板）

- JavaFX 提供多种类型的面板（pane）用于组织节点。（讲义该页为各布局面板的图示，PDF 提取文本未包含具体列表；已见到的有 Pane、StackPane、HBox。）

## 六、绘制形状（Shapes）

- 形状（Shapes）是用于**绘图**的节点，可以画：文本（text）、直线（line）、圆（circle）、矩形（rectangle）、椭圆（ellipse）、弧（arc）、多边形（polygon）和折线（polyline）。
- 形状的通用属性：
  - **fill**：填充形状内部的颜色。
  - **stroke**：绘制形状**轮廓线**的颜色。
  - **strokeWidth**：轮廓线的**宽度**。

### 6.1 Text（文本）

- Text 在起点 (x, y) 处显示一个字符串，放在面板（pane）中。

### 6.2 Line（直线）

- Line 用 **4 个参数**连接两个点：`startX`、`startY`、`endX`、`endY`。
- 示例：自定义面板类 `LinePane` 创建两条线，并把线的**终点**绑定到面板的 width、height 上——面板缩放时两条线随之改变。

### 6.3 Rectangle（矩形）

- Rectangle 由以下参数定义：`x`、`y`、`width`、`height`、`arcWidth`、`arcHeight`（后两个用于圆角）。

### 6.4 Ellipse（椭圆）

- Ellipse 由以下参数定义：`centerX`、`centerY`、`radiusX`、`radiusY`。
- 示例：通过定义 `MyEllipse` 类实现复用；因为它**继承 Pane 并覆写 `setWidth` / `setHeight` 方法**，所以可以随面板缩放。

### 6.5 Arc（弧）

- Arc 是**椭圆的一部分**，由以下参数定义：`centerX`、`centerY`、`radiusX`、`radiusY`、`startAngle`、`length`，以及弧类型（arc type）：
  - `ArcType.OPEN`（开放弧）
  - `ArcType.CHORD`（弦型，用弦闭合）
  - `ArcType.ROUND`（圆型/扇形，连接圆心闭合）

### 6.6 Polygon（多边形）与 Polyline（折线）

- **Polygon**：连接**一系列点（a sequence of points）**。
- **Polyline**：如果把 Polygon 换成 Polyline，显示效果类似，**区别在于起点和终点不相连**（Polygon 首尾相连，Polyline 不闭合）。

## 七、颜色（Color）

- 用 **Color 类**创建颜色。
- 采用 **RGBA 模型**（red 红、green 绿、blue 蓝、alpha 透明度/不透明度）。
  - 各分量取值从 **0.0（最暗）到 1.0（最亮）**。
  - 示例：`Color color = new Color(0.25, 0.14, 0.333, 0.51);`
- 也可以用**标准颜色常量**，例如：
  - `BEIGE`、`BLACK`、`BLUE`、`BROWN`、`CYAN`、`DARKGRAY`、`GOLD`、`GRAY`、`GREEN`、`LIGHTGRAY`、`MAGENTA`、`NAVY`、`ORANGE`、`PINK`、`RED`、`SILVER`、`WHITE`、`YELLOW`
  - 示例：`circle.setFill(Color.RED);`

## 八、图表（Charts）

- JavaFX 自带一组**开箱即用的图表组件**，做基础图表时不必每次从零编写。
- 内置图表组件包括：
  - `AreaChart`（面积图）
  - `BarChart`（柱状图）
  - `BubbleChart`（气泡图）
  - `LineChart`（折线图）
  - `PieChart`（饼图）
  - `ScatterChart`（散点图）
  - `StackedAreaChart`（堆叠面积图）
  - `StackedBarChart`（堆叠柱状图）

## 九、事件与事件处理（Events & EventHandler）

### 9.1 什么是事件（Event）

- 在 JavaFX GUI 应用中，当用户与应用的节点交互时，就说**发生了一个事件（an event is said to have occurred）**。例如：
  - 点击按钮（clicking on a button）
  - 移动鼠标（moving the mouse）
  - 通过键盘输入字符（entering a character through keyboard）
  - 从列表选择一项（selecting an item from list）
- **Event 是输入设备（如鼠标或触摸屏）的任何状态变化、用户动作（ActionEvent）或后台任务**。
- JavaFX 支持 **90 种不同类型的事件**，还可以**扩展 Event 类**自定义额外的事件类型。
- JavaFX 通过 **`EventHandler` 类**提供强大的支持：在状态发生任何变化时，执行单独定义的可执行代码。

### 9.2 EventHandler

- `EventHandler` 对象是**只有一个方法（`handle`）的对象**，实例化时需要**覆写（override）**这个方法。
- `EventHandler` 是**参数化（泛型）接口**，必须指定要处理的事件类型，例如 `MouseEvent`。

### 9.3 事件处理的两种写法：匿名类 vs Lambda 表达式

- 实现 EventHandler 可以用**匿名类（Anonymous Class）**；也可以用 **lambda 表达式**直接实现 `handle()` 方法。
- 讲义此页的具体示例代码未随 PDF 文本提取（为图片内容），以下为对应两种语法的标准写法示意，供参考：

```java
// 写法一：匿名类（Anonymous Class）
button.setOnAction(new EventHandler<ActionEvent>() {
    @Override
    public void handle(ActionEvent event) {
        System.out.println("Button clicked");
    }
});
```

```java
// 写法二：Lambda 表达式
button.setOnAction(event -> System.out.println("Button clicked"));
```

## 十、本周总结

- 学习了如何用 JavaFX（Stage、Scene、Node）开发丰富的 GUI 应用。
- 学习了如何绘制形状：圆、线、矩形、椭圆、弧、多边形、折线。
- 学习了如何实现属性绑定（property binding）。
- 课后：继续完成 Lab 11 的实验任务。

## 十一、实验部分（Lab 11）

- **本机未找到 Lab 11 实验讲义文件**（`.tmp_soe104` 目录及 `CST\SOE104\Lab` 目录中均无 Lab 11 文件），因此**无法总结 Lab 11 的具体实验任务、目标与代码写法**，此处不编造内容。
- 依据讲义总结页："Please continue to Lab 11 to complete Lab Tasks"——即第 11 周的实验承接本讲内容，预计围绕 JavaFX GUI（Stage/Scene/Node、绘制形状、属性绑定、事件处理）展开。
- 待拿到 Lab 11 讲义后，可补充实验任务总结。

## 十二、练习/考试要点

**常见考点**

1. **JavaFX 程序骨架**：主类必须 `extends Application`；覆写 `public void start(Stage primaryStage)`；`main` 中调用 `launch(args)`。`start()` 的参数类型是 **Stage**（易误写成 Scene）。
2. **三层结构**：`Stage`（窗口）→ `Scene`（场景）→ `Node`（组件）；Scene 通过 `Scene(node, width, height)` 创建；用 `setScene` 挂到 Stage，用 `show()` 显示。
3. **一个 Stage 同一时刻只能显示一个 Scene**，但运行时可更换；一个应用可有多个 Stage。
4. **节点分类**：分支节点（可含子节点，即父节点）vs 叶子节点（不可含子节点）；所有节点是 `javafx.scene.Node` 的子类。
5. **坐标系**：原点 (0,0) 在**左上角**，单位为像素。
6. **属性绑定**：为解决"窗口缩放后 Circle 不再居中"的问题，把 `centerX`/`centerY` 绑定到面板的 `width/2`、`height/2`（对应 `widthProperty().divide(2)` 等写法）。
7. **Color**：RGBA 四分量，取值 **0.0（最暗）~ 1.0（最亮）**；或用常量（如 `Color.RED`）配合 `setFill(...)`。
8. **形状构造参数**（易考填空/改错）：
   - `Line`：`startX, startY, endX, endY`（4 个坐标参数）。
   - `Rectangle`：`x, y, width, height, arcWidth, arcHeight`。
   - `Ellipse`：`centerX, centerY, radiusX, radiusY`。
   - `Arc`：再加 `startAngle`、`length` 与 `ArcType`（OPEN / CHORD / ROUND）。
   - `Polygon` 首尾相连；`Polyline` 首尾**不相连**。
   - 形状通用属性：`fill`（内部填充）、`stroke`（轮廓颜色）、`strokeWidth`（轮廓宽度）。
9. **布局面板**：`Pane`（自由定位）、`StackPane`（堆叠）、`HBox`（水平一行）、`Group`（节点集合）。
10. **事件**：事件 = 输入设备状态变化/用户动作（`ActionEvent`）/后台任务；JavaFX 支持 90 种事件类型；用 **`EventHandler`（泛型接口，需指定事件类型如 `MouseEvent`）** 处理，只需覆写一个 `handle()` 方法；可用匿名类或 lambda 实现。
11. **考试范围**：Chapter 14（JavaFX Basics）为主；**Chapter 15–16 自学、期末不考**。

**易错点**

- 忘了调用 `show()` → 窗口不会出现。
- `start(Stage primaryStage)` 参数写错类型。
- Color 各分量范围记成 0~255（那是别处的习惯），**JavaFX 中是 0.0~1.0**。
- 把 Polygon 与 Polyline 的差别搞反：Polygon 闭合、Polyline 不闭合。
- 事件处理器忘记指定泛型事件类型（`EventHandler<MouseEvent>` 等）。
- 只注意形状的构造参数个数，忽略 `ArcType` 参数的取值（OPEN/CHORD/ROUND）。

**做题技巧**

- 遇到"补全代码/改错"题：先检查**四个 import** 是否齐全（`javafx.application.Application`、`javafx.stage.Stage`、`javafx.scene.Scene`、`javafx.scene.control.Button`）。
- 判断构造器调用是否正确时，**数参数个数**：`Scene(node, width, height)` 是 3 个；`Line` 是 4 个坐标；`Ellipse` 是 4 个（centerX, centerY, radiusX, radiusY）。
- "缩放后图形不居中/不变"类问题 → 答案方向通常是**属性绑定（property binding）**。
- 事件处理选择题：`EventHandler` 只有一个方法 `handle`；lambda 写法是匿名类的简化，两者等价。
- 讲义中多处只展示 `start` 方法内的片段代码，完整代码（如 `LinePane`、`MyEllipse`）需结合主阅读教材 Chapter 14 理解。

[← 期末复习目录](README.md) · [离线阅读版](index.html#java-02)

# Java 5 章上 · 继承与多态

> 课程组作业题面 · 100 分。保留题目、示例和分值，省略提交说明。

## 一、程序阅读与填空

写出程序运行的输出结果，并进行解释（每题15分，共 60 分）

### 第 1 题

```java
class worker {
  int num;
  worker() {
    num += 5;
  }

  worker(int n) {
    num = n;
  }

  void workShow() {
    System.out.println("Inside worker method, num=" + num);
  }
}

class programmer extends worker {
  int num = 1;
  programmer(int n) {
    num += n;
  }

  void workShow() {
    System.out.println("Inside programmer method, num=" + num + ", super.num=" + super.num);
  }
}

public class Dispatch {
  public static void main(String args[]) {
    worker a = new programmer(10);
    a.workShow();
  }
}
```

### 第 2 题

```java
class Fu {
  boolean show(char a) {
    System.out.println(a);
    return true;
  }
}

class Demo extends Fu {
  public static void main(String[] args) {
    int i = 0;
    Fu f = new Fu();
    Fu f2 = new Demo();
    for (f.show('A'); i < 2 || f2.show('B'); f.show('C')) {
      i++;
      f2.show('D');
    }
  }

  @Override
  boolean show(char a) {
    System.out.println(a);
    return false;
  }
}
```

### 第 3 题

读程序题与填空

```java
class Animal {
  String name;

  Animal(String name) {
    this.name = name;
  }

  public void enjoy() {
    System.out.println("动物" + name + "的叫声……");
  }
}

class Cat extends Animal {
  String eyesColor;

  Cat(String n, String c) {
    super(n);
    eyesColor = c;
  }

  @Override
  public void enjoy() {
    System.out.println(eyesColor + "的猫" + name + "喵喵喵喵……");
  }
}

class Dog extends Animal {
  String furColor;

  Dog(String n, String c) {
    super(n);
    furColor = c;
  }

  @Override
  public void enjoy() {
    System.out.println(furColor + "的狗" + name + "汪汪汪汪……");
  }
}

class Bird extends Animal {
  Bird() {
    super("Poli");
  }

  @Override
  public void enjoy() {
    System.out.println("鸟儿" + name + "叽叽喳喳……");
  }
}

class AnimalCalls {
  private Animal pet;

  AnimalCalls(Animal pet) {
    this.pet = pet;
  }

  public void myPetEnjoy() {
    pet.enjoy();
  }
}

public class TestCall {
  public static void main(String args[]) {
    Cat c = new Cat("Tom", "蓝色");
    Dog d = new Dog("Ben", "黑色");
    Bird b = new Bird();
    AnimalCalls c1 = new AnimalCalls(c);
    AnimalCalls c2 = new AnimalCalls(d);
    AnimalCalls c3 = new AnimalCalls(b);
    c1.myPetEnjoy();
    c2.myPetEnjoy();
    c3.myPetEnjoy();
  }
}
```

(1)请给出程序运行结果，并解释结果（结果5分，解释5分）

(2) 方法

```java
AnimalCalls(Animal pet) {
        this.pet = pet;
}
```

是\_\_\_\_\_\_类的\_\_\_\_\_\_方法。（2分）

(3)该程序中，\_\_\_\_\_\_为超类，\_\_\_\_\_\_为子类。（2分）

(4) c2.myPetEnjoy()调用的是\_\_\_\_\_\_类的enjoy方法（1分）

### 第 4 题

读程序题与填空：先补齐程序中的下划线处，再写出程序在console端的输出结果，并解释。

```java
abstract class Person {
  public Person(String n) {
    name = n;
  }

  public abstract String getDescription();

  public String getName() {
    return name;
  }

  private String name;
}

class Employee extends Person {
  public Employee(String n, double s) {
    super(____);
    salary = ____;
  }

  public double getSalary() {
    return salary;
  }

  @Override
  public String getDescription() {
    return String.format("an employee with a salary of $%.2f", salary);
  }

  public void raiseSalary(double byPercent) {
    double raise = salary * byPercent / 100;
    salary += raise;
  }

  private double salary;
}

class Student extends Person {
  public Student(String n, String m) {
    super(n);
    major = m;
  }

  @Override
  public String getDescription() {
    return "a student majoring in " + major;
  }

  private String major;
}

public class PersonTest {
  public static void main(String[] args) {
    Person[] people = new Person[2];
    people[0] = new Employee("Employee A", 50000);
    (____ people[0]).raiseSalary(10);
    people[1] = new Student("Student B", "computer science");

    for (Person ____ : ____) {
      System.out.println(p.getName() + ", " + p.getDescription());
    }
  }
}
```

填空部分每空1分，共5分

输出结果（5分）：

解释（5分）

## 二、编程

编程（每题20分，共 40 分）

### 第 1 题

先定义一个接口Perarea，它有两个方法，一个是计算图形的面积，另一个是计算图形周长：

```java
double get_area();
  double get_perimeter();
```

再实现一个长方形和一个圆形的类，它们都实现了这个接口；再分别构造长为10，宽为5的长方形，以及半径为5的圆，然后通过接口分别打印出这两个图形的面积和周长。要写出输出结果。

### 第 2 题

本程序的数值默认都是double型。

（1）编写一个矩形类Rect，包含成员：

矩形的宽width；矩形的高height。

两个构造方法：一个带有两个参数，用于width和height属性初始化；一个不带参数，将矩形初始化为宽和高都为10。

两个实例方法：一个求矩形面积area()，另一个求矩形周长perimeter()。

（2）通过继承Rect类，编写一个具有确定位置的矩形类PlainRect，其确定位置用矩形的左上角坐标来标识。添加成员：

两个属性（矩形左上角坐标startX和startY）。

两个构造方法：一个带4个参数，用于对startX、startY、width和height属性初始化；一个不带参数，将矩形初始化为左上角坐标、长和宽都为0的矩形。

一个实例方法：判断某个点是否在矩形内部isInside(double x,double y)。如在矩形内，返回true, 否则，返回false。 （提示：点在矩形内需满足条件：x &gt;= startX &amp;&amp; x &lt;= (startX+width) &amp;&amp; y &lt; startY &amp;&amp; y &gt;= (startY-height)  ）

（3）编写PlainRect类的测试程序

创建一个左上角坐标为（10，10），长为20，宽为10的PlainRect对象；计算并打印输出矩形的面积和周长；

判断点(25.5，13)是否在矩形内，并打印输出相关信息。

> 填空位置用连续下划线标示。示例中两个人名已改为通用角色名。

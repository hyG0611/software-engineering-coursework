[← 期末复习目录](README.md) · [离线阅读版](index.html#java-05)

# Java 7 章 · 多线程

> 课程组作业题面 · 100 分。保留题目、示例和分值，省略提交说明。

## 一、单项选择

说明理由（对的为什么对，错的为什么错，每个选项都要评论）（共10分，每题5分，其中选对2分，解释3分）

### 第 1 题

要实现线程，可以从以下（     ）类继承。

- `A. Runnable`

- `B. Thread`

- `C. Throwable`

- `D. Stream`

### 第 2 题

关于线程设计，下列描述正确的是（    ）

- `A、线程对象必须实现Runnable接口`

- `B、启动一个线程直接调用线程对象的run()方法`

- `C、Java提供对多线程同步提供语言级的支持`

- `D、一个线程可以包含多个进程`

## 二、程序阅读

写出程序的输出结果，并进行解释（每题40分，共 40 分，其中运行结果20分，解释20分）

### 第 1 题

```java
public class MulTr1 implements Runnable {
  public void run() {
    synchronized (this) {
      try {
        for (int i = 0; i < 3; i++) {
          System.out.println(i);
          Thread.sleep(100);
          if (i == 1) {
            throw new InterruptedException("打断了");
          }
        }
      }
      catch (InterruptedException e) {
        System.out.println(e.getMessage());
      }
      finally {
        System.out.println("in finally");
      }
    }
  }
  public static void main(String[] args) {
    MulTr1 m1 = new MulTr1();
    Thread t1 = new Thread(m1);
    Thread t2 = new Thread(m1);
    t1.start();
    t2.start();
  }
}
```

## 三、阅读和改写程序

阅读和改写程序（50分，共1题）

### 第 1 题

阅读下面的程序，写出运行结果（如果不止一种，写出一种即可）；并按要求改写程序。（其中阅读程序部分20分，改写程序部分30分）。提示：本程序模拟两个Dota小兵（Creep）攻击一个玩家的场景。

```java
class Player {
  private int hp = 100; //体力

  public int getHP() {
    return hp;
  }

  public void setHP(int hp) {
    this.hp = hp;
  }
}

public class Creep implements Runnable {
  private Player player = new Player();

  @Override
  public void run() {
    synchronized (this) {
      for (int i = 0; i < 3; i++) {
        System.out.println(Thread.currentThread().getName() + " attack...");
        this.attack(20);
        System.out.println(Thread.currentThread().getName() + ": 当前player的hp值= " + player.getHP());
        if (player.getHP() <= 0) {
          System.out.println(Thread.currentThread().getName() + ": player is dead.");
          break;
        }
        try {
          Thread.sleep(100);
        }
        catch (InterruptedException e) {
        }
      }
      System.out.println(Thread.currentThread().getName() + " end.");
    }
  }

  public void attack(int y) { //攻击掉血
    player.setHP(player.getHP() - y);
  }

  public static void main(String[] args) {
    Creep r = new Creep();
    Thread ca = new Thread(r, "Creep-A");
    Thread cb = new Thread(r, "\t\t\tCreep-B");
    ca.start();
    cb.start();
  }
}
```

(1)写出运行结果，并进行解释，如果不止一种结果，写出一种即可（这部分20分，其中结果10分，解释10分）

(2)改写程序。上述程序采用的是同步块的方式，现改为采用同步方法的方式。要求达到和上述程序同样的输出结果（不考虑结果随机出现）。要求（这部分30分）：

（a）移除Creep类里的attack方法；移除run方法中的同步块。

（b）在Player类里新建一个同步方法：synchronized void beAttacked(int y)，模拟creep三次攻击的行为，并安照同样的内容输出。如果玩家血降到0后，该线程提前终止。

（c）main方法同之前的设置，创建两个线程。

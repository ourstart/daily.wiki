# 单例模式

   单例模式的原理

   有些对象只需要一个：线程池、缓存、硬件设备等

   如果多个实例会有造成冲突，结果的不一致性等问题

   是否可以用静态变量方法来实现？

   或者程序员之间协商个全局变量？

   单例模式：确保一个类最多只有一个实例，并提供一个全局访问点

   单例模式类图：
   
```
  public class Singleton {
    private boolean empty;
    private boolean boiled;
    private static Singleton uniqueInstance = null;

    private Singleton(){
        empty = true;
        boiled = false;
    }

    public static Singleton getInstance(){
        if (uniqueInstance == null) {
            uniqueInstance = new Singleton();
        }
        return uniqueInstance;
    }
```

   实例：巧克力工厂（填入巧克力、加入、完成等等）

   单例模式优化

      存在多线程问题，以下为解决方法：

           同步锁<synchronized在getInstance函数上>
```
public class Singleton {
    private boolean empty;
    private boolean boiled;
    private static Singleton uniqueInstance = null;

    private Singleton(){
        empty = true;
        boiled = false;
    }

    public static synchronized Singleton getInstance(){
        if (uniqueInstance == null) {
            uniqueInstance = new Singleton();
        }
        return uniqueInstance;
    }
```
           “急切”创建实例（在定义属性后面直接new单例对象）
```
public class Singleton {
    private boolean empty;
    private boolean boiled;
    private static Singleton uniqueInstance = new Singleton();

    private Singleton(){
        empty = true;
        boiled = false;
    }

    public static Singleton getInstance(){
        if (uniqueInstance == null) {
            uniqueInstance = new Singleton();
        }
        return uniqueInstance;
    }
```
           双重检查加锁法（属性加volatile）

```
public class Singleton {
    private boolean empty;
    private boolean boiled;
    public volatile static Singleton uniqueInstance = null;

    private Singleton(){
        empty = true;
        boiled = false;
    }

    public static Singleton getInstance(){
//        if (uniqueInstance == null) {
//            uniqueInstance = new Singleton();
//        }
//        return uniqueInstance;
        if (uniqueInstance == null) {
            synchronized (Singleton.class){
                if (uniqueInstance == null) {
                    uniqueInstance = new Singleton();
                }
            }
        }
        return uniqueInstance;
    }
```

   
      
# 
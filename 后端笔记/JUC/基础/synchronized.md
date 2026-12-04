
**synchronized 锁住的不是代码，也不是变量，而是一个对象关联的锁。**

## synchronized 三种使用方法
|使用方式|锁对象|
|---|---|
|`synchronized (obj)`|指定的 obj 对象|
|普通 synchronized 方法|当前实例对象 this|
|static synchronized 方法|当前类对应的 Class 对象|


## JVM 怎么知道

一个对象的对象头里的 **标志位**


**Java 里随便一个对象 `new Object()` 都能当锁（`synchronized(obj)`）**
**锁状态存在对象头里的 `Mark Word`**

## synchronized 三种使用方法
| 使用方式                   | 锁对象             |
| ---------------------- | --------------- |
| `synchronized (obj)`   | 指定的 obj 对象      |
| 普通 synchronized 方法     | 当前实例对象 this     |
| static synchronized 方法 | 当前类对应的 Class 对象 |


## 锁升级

1.偏向锁
2.轻量级锁 CAS自旋重试
3.重量级锁 线程真正的阻塞挂起



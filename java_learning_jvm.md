# jvm运行时数据区域<自动内存管理机制>

方法区(method area)、虚拟机栈(vm stack)、本地方法栈(native method stack)、堆(heap)、程序计数器(program counter register)

## 虚拟机栈

StackOverFlowError(线程请求栈深度大于虚拟机所允许的深度时抛出)

OutOfMemoryError(当扩展时无法申请足够的内存时抛出)

## 堆

java堆是被所有线程共享的一块内存区域

所有的**对象**都在堆上分配

java堆可以处于物理上不连续的内存空间中，只要逻辑上连续即可（实现上可以固定，也可以扩展-Xmx, -Xms控制）

无法满足时：OutOfMemoryError异常


## 方法区

方法区与heap一样，是所有线程共享的区域

存储的内容包括：类信息、编译后类字节码、常量、静态变量等

方法区(永久代)的回收：常量池的回收＋类型的卸载 （对这个区的卸载一般释放内存的效果不明显，但是有必要，有一些bug是由于此区未回收导致）

无法满足时将抛出：OutOfMemoryError异常<当常量池无法申请更多空间时抛出>


## 直接内存

不属于虚拟机运行时的数据区域

优点：提高性能，避免Java堆和Native堆之间来回复制数据











# jvm运行时数据区域

方法区(method area)、虚拟机栈(vm stack)、本地方法栈(native method stack)、堆(heap)、程序计数器(program counter register)

## 虚拟机栈

StackOverFlowError(线程请求栈深度大于虚拟机所允许的深度时抛出)

OutOfMemoryError(当扩展时无法申请足够的内存时抛出)

## 堆

java堆是被所有线程共享的一块内存区域

所有的**对象**都在堆上分配

java堆可以处于物理上不连续的内存空间中，只要逻辑上连续即可（实现上可以固定，也可以扩展-Xmx, -Xms控制）


## 方法区

方法区与heap一样，是所有线程共享的区域

存储的内容包括：类信息、编译后类字节码、常量、静态变量等







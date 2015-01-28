1，在C++11中，增加了memory order constaints：
enum memory_order {
    memory_order_relaxed,
    memory_order_consume,
    memory_order_acquire,
    memory_order_release,
    memory_order_acq_rel,
    memory_order_seq_cst
};
注意：memory_order_acquire的约束是强于memory_order_consume的，所以完全可以用memory_order_acquire来代替memory_order_consume。

2，讲解下acquire和release语义
如下图：

![http://preshing.com/images/synchronizes-with-guard.png](http://preshing.com/images/synchronizes-with-guard.png)

以上图片中讲解的语法原理是：写payload之后调用release语义写guard，那么就能够保证在其他线程读到guard等于1的时候，看到的payload一定是被赋值的那个值，因为通过aquire和release语义来同步数据了。
通过这个方式，我们让payload这个非原子操作变量在多个线程中间交互。

3，测量acquire语义的性能

g = Guard.load(memory_order_acquire);
if (g != 0)
    p = Payload;

下面的汇编代码是在Intel x86-64上的上面例子的实现

![http://preshing.com/images/acquire-intel.png](http://preshing.com/images/acquire-intel.png)

结果：On Intel x86-64, the Clang compiler generates compact machine code for this example – one machine instruction per line of C++ source code. This family of processors features a strong memory model, so the compiler doesn’t need to emit special memory barrier instructions to implement the read-acquire. It just has to keep the machine instructions in the correct order.

下面的汇编代码时在PowerPC上的实现：

![http://preshing.com/images/acquire-powerpc.png](http://preshing.com/images/acquire-powerpc.png)

结果：PowerPC is a weakly-ordered CPU, which means that the compiler must emit memory barrier instructions to guarantee acquire semantics on multicore systems. In this case, GCC used a sequence of three instructions, cmp;bne;isync, as recommended here. (A single lwsync instruction would have done the job, too.)
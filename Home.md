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
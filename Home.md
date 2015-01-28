### **1，在C++11中，增加了memory order constaints：**
注意：memory_order_acquire的约束是强于memory_order_consume的，所以完全可以用memory_order_acquire来代替memory_order_consume。

###  2，讲解下acquire和release语义
如下图：

![http://preshing.com/images/synchronizes-with-guard.png](http://preshing.com/images/synchronizes-with-guard.png)

以上图片中讲解的语法原理是：写payload之后调用release语义写guard，那么就能够保证在其他线程读到guard等于1的时候，看到的payload一定是被赋值的那个值，因为通过aquire和release语义来同步数据了。
通过这个方式，我们让payload这个非原子操作变量在多个线程中间交互。

### 3，测量acquire语义的性能

g = Guard.load(memory_order_acquire);
if (g != 0)
    p = Payload;

下面的汇编代码是在Intel x86-64上的上面例子的实现

![http://preshing.com/images/acquire-intel.png](http://preshing.com/images/acquire-intel.png)

结果：On Intel x86-64, the Clang compiler generates compact machine code for this example – one machine instruction per line of C++ source code. This family of processors features a strong memory model, so the compiler doesn’t need to emit special memory barrier instructions to implement the read-acquire. It just has to keep the machine instructions in the correct order.

下面的汇编代码时在PowerPC上的实现：

![http://preshing.com/images/acquire-powerpc.png](http://preshing.com/images/acquire-powerpc.png)

结果：PowerPC is a weakly-ordered CPU, which means that the compiler must emit memory barrier instructions to guarantee acquire semantics on multicore systems. In this case, GCC used a sequence of three instructions, cmp;bne;isync, as recommended here. (A single lwsync instruction would have done the job, too.)

下面是性能对比结果：

![http://preshing.com/images/acquire-timings.png](http://preshing.com/images/acquire-timings.png)

### 4，data dependency ordering
Now, I’ve said that PowerPC and ARM are weakly-ordered CPUs, but in fact, there are some cases where they do enforce memory ordering at the machine instruction level without the need for explicit memory barrier instructions. Specifically, these processors always preserve memory ordering between data-dependent instructions.

Two machine instructions, executed in the same thread, are data-dependent whenever the first instruction outputs a value and the second instruction uses that value as input. The value could be written to register, as in the following PowerPC listing. Here, the first instruction loads a value into r9, and the second instruction treats r9 as a pointer for the next load:

![http://preshing.com/images/data-dependency-1.png](http://preshing.com/images/data-dependency-1.png)

上图中：Because there is a data dependency between these two instructions, the loads will be performed in-order.
You may think that’s obvious. After all, how can the second instruction know which address to load from before the first instruction loads r9? Obviously, it can’t. Keep in mind, though, that it’s also possible for the load instructions to read from different cache lines. If another CPU core is modifying memory concurrently, and the second instruction’s cache line is not as up-to-date as the first, that would result in memory reordering, too! PowerPC goes the extra mile to avoid that, keeping each cache line fresh enough to ensure data dependency ordering is always preserved.

Data dependencies are not only established through registers; they can also be established through memory locations. In this listing, the first instruction writes a value to memory, and the second instruction reads that value back, establishing a data dependency between the two:



When multiple instructions are data-dependent on each other, we call it a data dependency chain. In the following PowerPC listing, there are two independent data dependency chains:



Data dependency ordering guarantees that all memory accesses performed along a single chain will be performed in-order. For example, in the above listing, memory ordering between the first blue load and last blue load will be preserved, and memory ordering between the first green load and last green load will be preserved. On the other hand, no guarantees are made about independent chains! So, the first blue load could still effectively happen after any of the green loads.

There are other processor families that preserve data dependency ordering, too. Itanium, PA-RISC, SPARC (in RMO mode) and zSeries all respect data dependency ordering at the machine instruction level. In fact, the only known weakly-ordered processor that does not preserve data dependency ordering is the DEC Alpha.

It goes without saying that strongly-ordered CPUs, such as Intel x86, x86-64 and SPARC (in TSO mode), also respect data dependency ordering.

### 5，Consume Semantics Are Designed to Exploit That
总结下：consume semantics 利用了cpu的dependency order，性能好些，但是最好别用吧（很多时候编译器也偷懒，直接把consume的内部实现，用acquire来代替）。




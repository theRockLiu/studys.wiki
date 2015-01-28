一、在C++11中，增加了memory order constaints：
enum memory_order {
    memory_order_relaxed,
    memory_order_consume,
    memory_order_acquire,
    memory_order_release,
    memory_order_acq_rel,
    memory_order_seq_cst
};
注意：memory_order_acquire的约束是强于memory_order_consume的，所以完全可以用memory_order_acquire来代替memory_order_consume。
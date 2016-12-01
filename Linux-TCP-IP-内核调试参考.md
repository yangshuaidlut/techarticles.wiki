#原理
##TCP 整体状态迁移图，从优化角度来讲，一个TCP连接只要进入了TW状态，就可以被回收，不需要等待完全关闭。
![](https://upload.wikimedia.org/wikipedia/commons/f/f6/Tcp_state_diagram_fixed_new.svg)
##Linux Socket参数图示，这些Buffer都是针对每一个Connection来建立的，因此需要根据每台机器处理连接的数量，内存情况，以及CPU速度来进行调整，目标是减少丢包，并且提高吞吐量。

#主要参数及意义

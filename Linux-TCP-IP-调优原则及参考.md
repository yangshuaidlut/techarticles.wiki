##根据系统特点估算TCP发送接收窗口大小，并进行调整
TCP 的性能取决于几个方面的因素。  

>1. 链接带宽（link bandwidth）（报文在网络上传输的速率）  
>2. 往返时间（round-trip time） 或 RTT（发送报文与接收到另一端的响应之间的延时）

当只关心带宽和RTT因素的时候，算出BDP（ Bandwidth Delay Product）：  

>BDP = link_bandwidth * RTT  

窗口应该设置为BDP两倍以上。

而为了能够最大的调整窗口，应该做如下的估算

>1.一次业务（transaction）调用通信往返最大业务数据量估算（例如一次Rest api 调用）  
>2.每个连接能够用的硬件内存也要估算，以免发生内存不足资源受限的问题  
>3.对于文件传输，媒体数据传输这种纯流数据场景，直接估算一下能够使用的带宽，以及RTT时间，然后乘以2就是每个链接能够用的窗口大小  

并且，专注于大流量IO的服务器和专注于业务的服务器应该在硬件上就分开，并且针对他们的特性不同来进行设置。

TCP 整体状态迁移图
从优化角度来讲，一个TCP连接只要进入了TW状态，就可以被回收，不需要等待完全关闭, 每台物理机，Socket资源极其有限（），默认一个Socket关闭到能够回收使用差不多得2分钟时间，
![](https://upload.wikimedia.org/wikipedia/commons/f/f6/Tcp_state_diagram_fixed_new.svg)
##Linux Socket参数图示



这些Buffer都是针对每一个Connection来建立的，因此需要根据每台机器处理连接的数量，内存情况，以及CPU速度来进行调整，目标是减少丢包，并且提高吞吐量。

#主要参数及意义

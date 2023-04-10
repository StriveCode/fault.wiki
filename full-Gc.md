# 定义
整堆包括新生代和老年代的垃圾回收称为Full GC（HotSpot VM里，除了CMS之外，其它能收集老年代的GC都会同时收集整个GC堆，包括新生代）。
# 危害
STW 时间会比较长，一旦发生，影响较大；
# 应急止损
* 单台服务器或部分服务器出现full Gc告警，在保证系统稳定的前提下，禁用机器，然后定位排查
* 大量或前几台机器出现full Gc告警，安全重启的方式恢复线上正常，禁用&保留一台机器用于问题定位
# 原因&解决
## 1.Metaspace区占满导致Full GC

**原因**：Metaspace区被占满并且无法释放空间，导致不断Full GC。

**解决办法**：先扩大Metaspace内存上限，再通过分析类直方图定位根因。该问题常见于反射、字节码增强等技术的使用。（执行时摘除服务流量CMS GC频繁触发）

## 2.CMS GC频繁触发

**原因**：**Young GC出现晋升失败**，提前触发CMS GC。如果Old区由于剩余空间太小或者碎片太多无法容量晋升对象，则会反复引起CMS GC。

**解决办法**：

* 降低CMS GC触发阈值（-XX:CMSInitiatingOccupancyFraction），确保每次Young GC对象晋升均有足够空间。

* 增大Survivor区，足够容纳所有存活对象，避免因Survivor区不足导致晋升规模变大。
## 3.分代配置不合理，导致Old区占用率增长过快，Full GC触发间隔低于预期
**原因**：

* -XX:MaxTenuringThreshold 设置过小，短命对象还没来得及过期就晋升到Old区。

* Survivor区过小无法容纳每次Young GC后所有存活对象，导致提前晋升。

* Young区过小，Eden区被快速填充，影响每次Young GC存活对象规模、缩短了对象GC cycle的累加周期，进而间接影响了每次Young GC的晋升规模

**解决方法**：

合理的分代配置可以遵循以下原则：

**如果是Parallel Scavenge收集器，关闭自适应策略：-XX:-UseAdaptiveSizePolicy**

**Young区空间不小于整个堆的50%，2GB Young / 4GB Heap 或者 4GB Young / 8GB Heap**

**尽量不要设置-XX:MaxTenuringThreshold，采用默认值15**

**尽量不要设置-XX:SurvivorRatio，如果要设置，则确保Survivor空间大于实际存活对象规模的峰值**

**总结**：延长Young GC发生间隔，尽量避免无效对象晋升
## 4.大量无效对象晋升，导致Old区占用率增长过快，Full GC触发间隔低于预期
**现象**：
* Full GC old区使用率呈现断崖式下跌
* 规律性出现大量对象晋升的情况

**原因**：在分代配置合理的情况下，该现象说明Old区存在大量缓存对象，且缓存失效周期远超过15次Young GC的周期

**解决**： 通过对比Old区的类直方图，找出主要增长的对象，进一步定位对象增长的主要原因
## 5.显示调用System.gc
**原因**：代码中显式调用了System.gc()方法，或通过命令工具调用（jmap -histo; jcmd GC.run）等。

**解决办法**：通过工具跟踪System.gc方法调用，打印其调用方。可用工具包括但不限于：Async-Profiler，BTrace。




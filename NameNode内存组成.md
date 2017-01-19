#概述

架构设计，元数据大致分为两个层次
- NameSpace管理层。

负责管理文件系统的树状结构以及文件与数据块的映射关系。NameSpace管理的元数据除内存常驻外，也会周期flush到持久化设备上的FsImage文件上。

- ###块管理层。

负责管理文件系统中文件的物理块与实际存储位置的映射关系BlocksMap。BlockMaps元数据只在内存中存在。

  当namenode发生重启时，首先从持久化设备中读取FsImage构建Namespace，之后根据datanode汇报信息重新构造BlocksMap。这两部分数据结构占据namenode大部分的JVM Heap空间。

![alt text](http://tech.meituan.com/img/hdfs/hdfs.png "内存结构")

  除了对文件系统本身元数据的管理之外，NameNode还需要维护整个集群的机架及DataNode的信息，Lease管理以及集中式缓存引入的缓存管理等等。这几部分数据结构空间占用相对固定，且占用较小。

  测试数据显示，NameSpace目录和文件总量到2亿，数据块总量到3亿后，常驻内存使用量超过90G。


#概述

架构设计，元数据大致分为两个层次
- NameSpace管理层。

负责管理文件系统的树状结构以及文件与数据块的映射关系。NameSpace管理的元数据除内存常驻外，也会周期flush到持久化设备上的FsImage文件上。

- 块管理层。

负责管理文件系统中文件的物理块与实际存储位置的映射关系BlocksMap。BlockMaps元数据只在内存中存在。

当namenode发生重启时，首先从持久化设备中读取FsImage构建Namespace，之后根据datanode汇报信息重新构造BlocksMap。这两部分数据结构占据namenode大部分的JVM Heap空间。

![alt text](http://tech.meituan.com/img/hdfs/hdfs.png "内存结构")

除了对文件系统本身元数据的管理之外，NameNode还需要维护整个集群的机架及DataNode的信息，Lease管理以及集中式缓存引入的缓存管理等等。这几部分数据结构空间占用相对固定，且占用较小。

测试数据显示，NameSpace目录和文件总量到2亿，数据块总量到3亿后，常驻内存使用量超过90G。


#内存全景

如前述，NameNode整个内存结构大致分为四个部分，NameSpace，BlocksMap,NetwordTopology及其他。

![alt text](http://tech.meituan.com/img/hdfs/namenodemem.png "内存结构")

- Namespace：维护整个文件系统的目录树结构及目录树上的状态变化；
- BlockManager：维护整个文件系统中与数据块相关的信息及数据块的状态变化；
- NetworkTopology：维护机架拓扑及DataNode信息，机架感知的基础；
- 其它：
 --LeaseManager：读写的互斥同步就是靠Lease实现，支持HDFS的Write-Once-Read-Many的核心数据结构；
 --CacheManager：Hadoop 2.3.0引入的集中式缓存新特性，支持集中式缓存的管理，实现memory-locality提升读性能；
 --SnapshotManager：Hadoop 2.1.0引入的Snapshot新特性，用于数据备份、回滚，以防止因用户误操作导致集群出现数据问题；
 --DelegationTokenSecretManager：管理HDFS的安全访问；
 --另外还有临时数据信息、统计信息metrics等等。



## 整体目标

- 满足云原生数据库的研发需求（预计2021年初开始实施）
    - 提供用户态的文件读写接口（数据库功能需求）
    - 读、写请求需要满足 < 1ms的要求（数据库性能需求）
    - 支持每30分钟打一次快照（数据库备份）
    - 单写实例、多读实例文件（镜像库）
- 企业级应用需求
    - 支持2地3中心方式的全局化部署
- 内部改进的需求（当前及2021年实施部分）
    - 快照方式的改进
    - 采用COW方式，不需要使用LOG方式来维持写的事务
    - 性能优化：bRaft的multi raft改进，大io的性能优化，RDMA，io_uring等
    - 数据一致性运行时检测和恢复
    - 做为Cache中间层的方案，(参考open cache acceleration system OR bcache)
    - 存储系统块级别的Deduplication (inline/post)
- 支持云原生中间件（预计2021年实施部分）
    - 支持文件存储（类似cephfs）
    - EC pool
    - Deduplication
    - 性能优化需求
    - 增加对SAS硬盘和混合硬盘的支持
- 发展开源社区（预计2021年实施部分）


## 需求特性列表（根据整体目标拆分出来）

- 性能优化目标
    - 数据库性能需求
    - 中间件性能需求(Kafka, message queue等)
    - 本身性能目标
- 成本优化目标
    - 替代公司现有的所有本地存储到云存储(内生需求)
    - 与Ceph结合提供高性能低成本的解决方案，类似磁盘中的混合盘
    - 尝试压缩/Deduplication的方案来进一步降低成本提升竞争力
- 稳定性需求
    - 数据一致性
    - 数据快照
    - 数据备份
- 吸引外部企业开发者需求
    - 适用于广域网环境的存储系统
- 加入基金会的需求
    - Apache/CNCF/开放原子基金会
    - 获取相关基金会的认证


## 性能优化路径

- bRaft的multi raft优化
    - 单/n个raft实例可配置，单实例支持multi CopySets
- RPC性能优化 
    - 512KB响应时间控制在1~3ms左右？
- 网络性能以及延迟优化
    - RDMA
    - TCP流控协议修改（QUIC？）
- IO性能优化
    - 采用IO_Uring方式来处理网络IO以及存储IO，来进一步提升IO性能
    - Cache层实现(LRU)，主要是为最近更新内容的读Cache(由于采用DIO的方式，使用不到文件系统Cache，使用这个Cache可以更精准控制内存)
    - 用较小的傲腾(64G/128G)替换掉raid卡的配置(基于硬盘的bcache)，采用sas卡的方式连接，进一步释放磁盘的io性能
- 写放大性能优化
    - 大IO写采用COW方式，去掉LOG层的写放大
    - 小IO可能还是会保持LOG方式
    - OR Modify CEPH BlueStore？


## 成本优化路径

- Curve的中间cache层实现，后台对接Ceph
    - 能降低整体存储系统的成本，ceph采用16+4副本 OR 20+4 副本
    - 提升存储系统本身的稳定性，存储系统稳定性不受ceph的性能抖动的影响
    - Cache设计参考intel cas 和 bcache，直接对接ceph（替换ceph cache tier方案）
- Deduplication，针对中间件以及云盘业务
- Snapshot备份的Deduplication，压缩，加密
- 支持混合硬盘/SAS硬盘


## 功能特性拆分

- 支持用户态文件操作接口，支持单写实例、多读实例，给DB用
- Snapshot多版本的支持，平均30分钟打一次快照
- Block based Deduplication
- COW or BlueStore
- Data一致性检测
- 两地三中心部署
- CNCF容器存储系统认证等
- 替换Kafka的存储(需要满足成本更低，性能更高的情况)
- 替换其它中间件的存储(需要满足成本更低，性能更高的情况)
- 支持类似cephfs方式的文件存储（k8s需求）


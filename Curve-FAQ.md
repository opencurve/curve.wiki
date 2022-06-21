
## 关于Curve
**1. Curve是什么？/ What is Curve?**

Curve 是一款高性能、易运维、云原生的开源分布式存储系统。可应用于主流的云原生基础设施平台：
- 对接 OpenStack 平台为云主机提供高性能块存储服务；
- 对接 Kubernetes 为其提供 RWO、RWX 等类型的持久化存储卷；
- 对接 PolarFS 作为云原生数据库的高性能存储底座，完美支持云原生数据库的存算分离架构；
- Curve 亦可作为云存储中间件使用 S3 兼容的对象存储作为数据存储引擎，为公有云用户提供高性价比的共享文件存储。

Curve is a high-performance, easy-to-operate, cloud-native open source distributed storage system. Applicable to mainstream cloud-native infrastructure platforms:
- Connect to the OpenStack platform to provide high-performance block storage services for cloud VM;
- Connect to Kubernetes to provide persistent storage volumes of RWO, RWX and other types;
- Connecting with PolarFS as a high-performance storage base for cloud-native databases, it perfectly supports the storage-computation separation architecture of cloud-native databases;
- Curve can also be used as a cloud storage middleware to use S3-compatible object storage as a data storage engine, providing cost-effective shared file storage for public cloud users.


**2. Curve与Ceph的区别是什么？ / What is the difference between Curve and Ceph?**

Curve与Ceph从架构设计到具体的功能实现都有比较大的区别，以下仅列出一些大概区别，如果你想了解某些细节差异，可以通过微信群/slack/论坛联系我们沟通确认：
- 从一致性协议来说，Curve使用Raft协议实现一致性，Ceph是Paxos协议；
- 从空间分配方式来说，Curve是通过中心化的元数据服务来调度分配，Ceph是通过CRUSH算法hash方式分配；
- 从存储形态上来说，Curve目前支持块存储（CurveBS）、文件存储（CurveFS），Ceph在这两个形态之外还支持对象存储
- 其他大的差异包括：CurveBS支持基于PolarFS的云原生数据库存储底座（如PolarDB for postgresql等）；CurveBS快照会转存到对象存储系统；Curve FS支持将数据保存到兼容S3协议的对象存储系统（可以在公有云场景下部署），后续还会支持在CurveBS和S3之间进行数据生命周期管理；
- 具体到详细的功能对比，可以参考“Curve功能清单”，另外还有一些功能在开发计划中

Curve and Ceph are quite different from architecture design to specific function implementation. The following only lists some general differences. If you want to know some details, you can contact us through WeChat group/slack/forum to communicate and confirm:
- From the perspective of the consistency protocol, Curve uses the Raft protocol to achieve consistency, and Ceph is the Paxos protocol;
- From the perspective of space allocation, Curve is allocated through a centralized metadata service, and Ceph is allocated by hashing the CRUSH algorithm;
- In terms of storage form, Curve currently supports block storage(CurveBS) and file storage(CurveFS), and Ceph supports object storage in addition to these two forms
- Other major differences include: Curve BS supports PolarFS-based cloud-native database storage bases (such as PolarDB for postgresql, etc.); CurveBS snapshots will be transferred to object storage systems; CurveFS supports saving data to object storage systems compatible with the S3 protocol (can be deployed in public cloud scenarios), and will support data lifecycle management between CurveBS and S3 in the future;
- For detailed function comparison, you can refer to "Curve function list", and some functions are in the development plan

**3. Curve与CubeFS的区别是什么？ / What is the difference between Curve and CubeFS?**

最大的区别是： Curve支持块存储，不支持对象存储，CubeFS反之；另外Curve FS可以在公有云场景下对接S3存储引擎部署使用。如果你想了解某些细节差异，可以通过微信群/slack/论坛联系我们沟通确认。

The biggest difference is that Curve supports block storage, but not object storage, while CubeFS is the other way around. In addition, Curve FS can be deployed with S3 storage engines in public cloud scenarios. If you want to know some differences in details, you can contact us through WeChat group/slack/forum to communicate and confirm.

**4. Curve与OpenEBS的区别是什么？ / What is the difference between Curve and OpenEBS?**

最大的区别是： Curve支持文件存储。如果你想了解某些细节差异，可以通过微信群/slack/论坛联系我们沟通确认。

The biggest difference: Curve supports file storage. If you want to know some differences in details, you can contact us through WeChat group/slack/forum to communicate and confirm.

**5. Curve与JuiceFS的区别是什么？ / What is the difference between Curve and JuiceFS?**

最大的区别是： Curve支持块存储，CurveFS支持CurveBS存储后端，也支持S3存储后端，后续还会支持在CurveBS和S3之间进行数据生命周期管理。如果你想了解某些细节差异，可以通过微信群/slack/论坛联系我们沟通确认。

The biggest difference is that Curve supports block storage, CurveFS supports the CurveBS storage backend, and also supports the S3 storage backend, and will support data lifecycle management between CurveBS and S3 in the future. If you want to know some differences in details, you can contact us through WeChat group/slack/forum to communicate and confirm.

**6. Curve能用在什么场景下？ / In what scenarios can Curve be used?**

Curve能使用的主要场景如下：
- 对接 OpenStack 平台为云主机提供高性能块存储服务；
- 对接 Kubernetes 为其提供 RWO、RWX 等类型的持久化存储卷；
- 对接 PolarFS 作为云原生数据库的高性能存储底座，完美支持云原生数据库的存算分离架构；
- Curve 亦可作为云存储中间件使用 S3 兼容的对象存储作为数据存储引擎，为公有云用户提供高性价比的共享文件存储；
- 支持在物理机上挂载使用块设备或FUSE文件系统


The main scenarios where Curve can be used are as follows:
- Connect to the OpenStack platform to provide high-performance block storage services for cloud hosts;
- Connect to Kubernetes to provide persistent storage volumes of RWO, RWX and other types;
- Connecting with PolarFS as a high-performance storage base for cloud-native databases, it perfectly supports the storage-computation separation architecture of cloud-native databases;
- Curve can also be used as a cloud storage middleware to use S3-compatible object storage as a data storage engine, providing cost-effective shared file storage for public cloud users;
- Support mount using block device or FUSE file system on physical machine

**7. Curve的云原生存储能力是如何体现的？ / How does Curve's cloud-native storage capability manifest?**

主要体现在以下几点：
- 云原生部署：支持curveadm+docker部署方式；支持helm部署方式；支持chart部署方式；后续有计划支持rook部署方式
- 云原生使用：支持CSI配合K8S作为持久化卷使用（RWO、RWX等）
- 云原生运维：支持curveadm+docker运维，计划支持rook运维

Mainly reflected in the following points:
- Cloud native deployment: support curveadm+docker deployment method; support helm deployment method; support chart deployment method; follow-up plans to support rook deployment method
- Cloud native use: support CSI with K8S as persistent volume (RWO, RWX, etc.)
- Cloud native O&M: support curveadm+docker O&M, plan to support rook O&M

**8. Curve是否有在生产环境使用过？规模如何？稳定性如何？有无出现过大规模故障？ / Has Curve been used in a production environment? What is the scale? How is the stability? Has there been a massive failure?**

CurveBS块存储已在网易内部使用近3年，运行稳定，存储数据量数PB，无大规模故障。另外也有多家社区用户在使用CurveBS，目前未收到大规模故障反馈。

CurveFS目前还未发布稳定版本（近期即将发布），发布后也会首先在网易内部落地使用。


CurveBS block storage has been used within NetEase for nearly 3 years (since mid-2019), with serveral PB data storage, and no large-scale failures. In addition, many community users are using CurveBS, and no large-scale failure feedback has been received so far.

CurveFS has not yet released a stable version (will be released in the near future), and it will first be used within NetEase after its release.

**9. Curve的Roadmap是什么？ / What is Curve's Roadmap?**

- 中文版：https://github.com/opencurve/curve/wiki/Roadmap_CN
- English：https://github.com/opencurve/curve/wiki/Roadmap



**10. Curve开源的目标/目的是什么？ / What is the goal/purpose of Curve open source?**

在现今的云基础设施领域，云原生应用如火如荼的在互联网行业落地，传统行业也开始有所实践。但是如果我们深入调查云原生基础设施3大板块：计算、存储、网络，你就能发现，云原生存储项目非常稀缺，开源的更少，如果再附加上稳定、高性能、公有云私有云均可使用的灵活弹性、简单易运维这些云原生场景下对存储系统的基础要求，则市面上基本没有合适的系统可供选择。基于上述原因，我们在2018年决定立项研发更好用的云原生存储系统：Curve。

Curve最初的立项目标只是解决网易集团内部使用开源Ceph存储的痛点，网易数帆作为云原生领域的实践者和领头羊，在给各类行业客户落地过程中，也深刻理解了上述客户痛点。为此我们决定将内部的Curve项目开源出来，让更多的客户享受到Curve的云原生存储优势。


Curve的愿景：将Curve打造成为性能卓越、全场景适用、稳定易运维的开源云原生分布式存储系统。


In today's cloud infrastructure field, cloud native applications are in full swing in the Internet industry, and traditional industries have begun to practice. But if we deeply investigate the three major sectors of cloud-native infrastructure: computing, storage, and network, you can find that cloud-native storage projects are very scarce, and even less open source. The basic requirements for storage systems in cloud-native scenarios such as usable flexibility, simplicity and ease of operation and maintenance, there are basically no suitable systems on the market to choose from. Based on the above reasons, in 2018, we decided to establish a project to develop a better cloud-native storage system: Curve.

The initial goal of Curve was to solve the pain points of using open source Ceph storage within NetEase Group. NetEase Shufan, as a practitioner and leader in the cloud native field, has also deeply understood the above-mentioned customer pain points in the process of landing for customers in various industries. For this reason, we decided to open source the internal Curve project so that more customers can enjoy the advantages of Curve's cloud-native storage.


Curve's vision: to build Curve into an open source cloud-native distributed storage system with excellent performance, applicable to all scenarios, stable and easy operation and maintenance.

**11. Curve社区的沟通渠道有哪些？ / What are the communication channels of the Curve community?**


- 微信群：添加微信号opencurve_bot邀请进群
- 论坛：https://ask.opencurve.io/
- slack：cloud-native.slack.com，channel #project_curve
- GitHub isue：https://github.com/opencurve/curve/issues
- 邮件列表：即将上线

` `

- WeChat group: add WeChat opencurve_bot to invite into the group
- Forum: https://ask.opencurve.io/
- slack: cloud-native.slack.com, channel #project_curve
- GitHub isue: https://github.com/opencurve/curve/issues
- Mailing list: Coming soon



## 部署运维相关  @chenjingli

1. Curve部署的最低配置是什么？


2. Curve生产环境的推荐配置是什么？

3. Curve的部署工具是什么？有无指导手册？


4. Curve运维排障工具有哪些？如命令行、dashboard、监控系统等？


5. 如果我在部署或运维过程中遇到了无法解决的问题，如何获取Curve社区的支持？


6. Curve是否支持物理机安装包方式的手工部署？


7. Curve如何扩容？扩容是否会影响业务IO？


8. Curve如何升级？升级过程中是否影响业务IO？

9. Curve是否支持缩容？


10. Curve是否支持同城双活？异地容灾？两地三中心？

11. Curve是否支持超融合部署？

12. Curve是否支持rook？是否可以用k8s部署？


## 版本发布及打包相关 @chenwei
1. Curve版本发布周期是什么样的？版本号是如何定义的？

2. Curve目前的稳定版本是哪个？如何找到最新的稳定版？

3. Curve 1.x和2.x版本的区别是什么？


4. Curve是否有商业化版本？是否有商业化版本开发计划？我是否可以获取商业化支持？

5. Curve块存储和文件存储的版本是独立发布的吗？如何获取两者的发行版？

6. 我改了Curve代码，如何发布自己的版本？

7. Curve发布的版本都支持哪些操作系统发行版？

8. Curve是否可以在ARM64平台运行？相关版本如何获取？

10. Curve除了AMD64、ARM64平台之外，还支持哪些CPU架构的平台？



## 架构相关 @lxc & @wp
1. Curve的部署架构是什么样的？我能把Curve用在哪些基础设施场景？

2. Curve支持的业务场景有哪些？

3. Curve的技术架构是什么样的？Curve块存储和文件存储的技术架构有何区别？


4. Curve和Ceph的技术架构区别是什么？


5. Curve技术架构的先进性体现在哪里？

6. Curve技术架构是否存在短板？比如在可靠性、可用性、性能等方面？

7. Curve技术架构的演进方向是什么？对新硬件、新平台的支持有何规划？




## 功能相关 @lxc & @wp

**1. Curve的功能清单在哪里可以看到？ / Where can I find a list of Curve's features?**

- https://github.com/opencurve/curve/wiki/Feature-list  @lxc 待补充内容（中英双语版本）

**2. Curve是否可以对接kubevirt？ / Can Curve be used by kubevirt?**

可以通过Curve-CSI进行对接（依赖nbd内核模块），Curve-CSI仓库地址：https://github.com/opencurve/curve-csi

Can be connected through Curve-CSI (depending on nbd kernel module), Curve-CSI repository: https://github.com/opencurve/curve-csi

**3. Curve对接QEMU是否要自行编译QEMU？从哪里找到相关补丁？ / Do I need to compile QEMU by myself when connecting to QEMU? Where can I find relevant patches?**

是的，需要编译QEMU，补丁仓库地址：https://github.com/opencurve/curve-qemu-block-driver

Yes, you need to compile QEMU, patches repository: https://github.com/opencurve/curve-qemu-block-driver


**4. Curve对接Libvirt是否要编译Libvirt？相关补丁在那里获取？ / Do I need to compile Libvirt by myself when connecting to Libvirt? Where can I find relevant patches?**

是的，需要编译Libvirt，补丁仓库地址：https://github.com/opencurve/curve-qemu-block-driver

Yes, you need to compile Libvirt, patches repository: https://github.com/opencurve/curve-qemu-block-driver


**5. Curve是否支持块存储？文件存储？对象存储？ / Does Curve support block storage? file storage? Object storage?**

Curve支持块存储、文件存储，不支持对象存储（基于文件存储扩展支持S3协议接口在计划中）。

Curve supports block storage and file storage, but does not support object storage (the S3 protocol interface based on file storage extension is planned).

**6. Curve是否支持客户端缓存？缓存的可靠性、数据一致性如何保证？ / Does Curve support client-side caching? How to ensure cache reliability and data consistency?** @lxc 确认答复是否准确

CurveBS块存储不支持客户端缓存，服务端缓存可以理解为是文件系统的pagecache。

CurveFS文件存储支持客户端缓存，包括内存和磁盘两种形态：内存缓存的数据可靠性无法保证（遵循POSIX语义，未flush或者close的数据可能丢失）；磁盘缓存需要由磁盘本身可靠性保证（建议使用RAID1等冗余模式）。多客户端的缓存数据一致性无法保证，但会定期更新，如果有强一致性需求，建议关闭磁盘缓存。

有关缓存的实现细节可以参考：[Caches](https://github.com/opencurve/curve/wiki/Curve%E6%BA%90%E7%A0%81%E5%8F%8A%E6%A0%B8%E5%BF%83%E6%B5%81%E7%A8%8B%E6%B7%B1%E5%BA%A6%E8%A7%A3%E8%AF%BB#16-caches)

CurveBS block storage does not support client-side caching, and server-side caching can be understood as the pagecache of the file system.

CurveFS file storage supports client-side caching, including memory and disk: the data reliability of memory cache cannot be guaranteed (following POSIX semantics, data that is not flushed or closed may be lost); disk caching needs to be guaranteed by the reliability of the disk itself (recommended Use redundant modes such as RAID1). The cache data consistency of multiple clients cannot be guaranteed, but it will be updated regularly. If there is a strong consistency requirement, it is recommended to turn off the disk cache.

The implementation details of the cache can refer to [Caches](https://github.com/opencurve/curve/wiki/Curve%E6%BA%90%E7%A0%81%E5%8F%8A%E6%A0%B8%E5%BF%83%E6%B5%81%E7%A8%8B%E6%B7%B1%E5%BA%A6%E8%A7%A3%E8%AF%BB#16-caches).

**7. Curve服务端是否支持磁盘缓存？或者说类似ceph的wal/db缓存盘如何配置？ / Does the Curve server support disk caching? Or how to configure the wal/db cache disk similar to ceph?**

可以将CurveBS chunkserver的wal文件保存到高性能磁盘设备上，数据盘使用低速磁盘设备。部署工具的支持正在开发中。

The wal file of the CurveBS chunkserver can be saved to a high-performance disk device, and the data disk uses a low-speed disk device. Deployment tool support is in development.


**8. Curve是否支持不同磁盘类型组成不同的存储池？ / Does Curve support different disk types to form different storage pools?**

暂不支持，相关功能已在开发计划中。

Currently not supported, related functions are already in the development plan.

**9. Curve是否支持存储池扩容？是否支持缩容？ / Does Curve support storage pool scale-out? Does it support scale-in?** @lxc  确认答复是否正确

支持存储池扩容，暂不支持缩容。

Storage pool scale-out is supported, but shrinking(or scale-in) is not currently supported.

**10. Curve是否支持回收站？删除的卷或者目录是否还能找回？ / Does Curve support RecycleBin? Can the deleted volume or directory be recovered?**

CurveBS卷支持回收站功能，删除的卷在回收站清理前可以找回。CurveFS回收站功能也在开发中。

CurveBS volumes support RecycleBin, and deleted volumes can be retrieved before the RecycleBin is cleaned. CurveFS RecycleBin feature is also under development.

**11. Curve是否支持XX硬件（如Optane、NVMe、RDMA网卡等）？ / Does Curve support XX hardware (such as Optane, NVMe, RDMA network cards, etc.)?**

Curve本身对硬件没有特殊要求，但要利用好这些新型硬件，还需要软件的优化配合，这些都在计划中，有些已经在开发中，具体问题可以通过论坛、微信群等渠道联系我们进行详细交流。

Curve itself has no special requirements for hardware, but to make good use of these new hardware, software optimization is also required. These are all planned, and some are already under development. For specific questions, please contact us through forums, WeChat groups and other channels for detailed communication.



## 性能相关 @lxc

1. Curve的性能指标是什么样的？

2. Curve测试过哪些硬件规格下的性能？

3. Curve的性能相比Ceph高不少是怎么做到的？

4. Curve在性能优化方面的规划有哪些？演进方向是？



## 云原生数据库相关 @xcj
1. Curve支持云原生数据库的架构是什么样的（以polardb for pg为例）？

2. Curve在云原生数据库场景下的性能表现如何？有无相关指标数据？

3. Curve是否可以作为其他云原生数据库的存储底座？

4. Curve是否可以作为kafka、redis、Elastic Search等中间件的存储底座？

## 开发测试相关 @cjl

1. Curve编译环境怎么搭建？


2. Curve开发环境怎么搭建？我想调试Curve代码，怎么部署一套最小规模的开发集群？


3. Curve测试代码有哪些类型？我如果要给Curve贡献代码，需要补充哪些测试用例或测试代码？

## 如何贡献代码 @lxc
1. 我想给Curve贡献代码，需要提前完成哪些准备工作？

2. 如何保证我贡献的代码质量符合Curve项目要求？

3. 我贡献的代码如何才能被Curve社区merge？


4. 新手参与者该怎么逐步上手Curve项目？推荐路径是？


5. 除了提交代码给Curve项目外，我还能给Curve社区做哪些有意义的事情？





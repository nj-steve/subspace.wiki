### requrement
| Hardware  | Specs    | 
| ------    | ------   | 
| CPU | 4Core+      | 
| RAM | 8GB+     | 
| SWAP | 4GB+     | 
| Storage | 100GB+  SSD    | 


RAID of any kind is pointless and can only harm performance and/or rewards. RAID0 will most likely make things slower rather than faster (application benefits from knowing underlying hardware topology). RAID1 or any other redundancy level is 100% pointless too since farms are stateless and can be removed if a disk breaks without losing data on other disks, it'll just make thing slower and reduce the effective capacity that can be used for farming, reducing farming rewards for literally no benefit in exchange.<br/>
任何类型的 RAID 都是毫无意义的，只会损害性能和/或奖励。 RAID0 很可能会使事情变得更慢而不是更快（应用程序受益于了解底层硬件拓扑）。 RAID1 或任何其他冗余级别也是 100% 毫无意义的，因为场是无状态的，如果磁盘损坏可以删除，而不会丢失其他磁盘上的数据，它只会使速度变慢并减少可用于场的有效容量，从而减少农业奖励实际上没有任何回报。


You can use any file system with default settings, we advise against their use for Subspace but in the case of CoW file systems like ZFS or BTRFS you need to disable CoW for the farmer directory, or adjust the recordsize.<br/>
In order to disable CoW on BTRFS, run the command chattr +C /your_farmer_directory/.<br/>
In case of ZFS, you can try adjusting the recordsize by running zfs set recordsize=128K tank/dataset, or creating a separate dataset for the farmer with adjusted recordsize parameters.<br/>
您可以使用任何具有默认设置的文件系统，我们建议不要将它们用于 Subspace，但对于 ZFS 或 BTRFS 等 CoW 文件系统，您需要为 farmer 目录禁用 CoW，或调整记录大小。

要在 BTRFS 上禁用 CoW，请运行命令 chattr +C /your_farmer_directory/。

对于 ZFS，您可以尝试通过运行 zfs set recordsize=128K Tank/dataset 来调整记录大小，或者使用调整后的记录大小参数为农户创建单独的数据集。
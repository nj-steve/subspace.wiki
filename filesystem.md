### Linux Filesystem Recommendations

SWAP: A swap file is necessary only if your system has a low amount of RAM.<br/>
SWAP：仅当您的系统 RAM 量较少时才需要交换文件。

RAID: Avoid redundancy setups (RAID1/5/6, RAIDZ) for filesystems with plots. The subspace farmer uses checksums for data integrity and can often recover corrupted blocks. Use scrub for maintenance. RAID0 accomplishes little more than to put more of your plots at risk in case of a drive failure.<br/>
RAID：避免对具有绘图的文件系统进行冗余设置（RAID1/5/6、RAIDZ）。子空间农夫使用校验和来确保数据完整性，并且通常可以恢复损坏的块。使用磨砂膏进行保养。 RAID0 的作用只不过是在驱动器发生故障时使更多的地块面临风险。

ext4: The recommended formatting command for drives dedicated solely to subspace is sudo mkfs.ext4 -m 0 -T largefile4 /path/to/dev, as it maximizes usable space and the plot resizing functionality operates flawlessly. Previously recommended striping and chunk size parameters have not demonstrated any appreciable benefit or harm. <br/>
ext4：对于专用于子空间的驱动器，建议的格式化命令是 sudo mkfs.ext4 -m 0 -T largefile4 /path/to/dev，因为它可以最大化可用空间，并且绘图调整大小功能可以完美运行。之前推荐的条带化和块大小参数尚未显示出任何明显的好处或坏处。

XFS: No longer recommended as attempting to resize the plot (larger or smaller) with the drive nearly full (98%+) will render the plot unfarmable unless sufficient extra space can be freed up by means other than trying to shrink the plot (try deleting piece_cache.bin if this happens to you). Full XFS disk utilization can only be achieved during the plot's initial creation, and will still yield less usable space than the ext4 recommendation above.<br/>
XFS：不再建议在驱动器接近满（98％+）的情况下尝试调整地块大小（更大或更小）将使地块无法耕种，除非可以通过尝试缩小地块以外的方式释放足够的额外空间（尝试如果您遇到这种情况，请删除piece_cache.bin）。完全的 XFS 磁盘利用率只能在绘图的初始创建期间实现，并且仍然会产生比上面 ext4 建议更少的可用空间。

CoW Filesystems: Avoid using Copy-on-Write (CoW) file systems (like ReFS, BTRFS, ZFS, bcachefs, HAMMER) with Subspace. If using BTRFS, disable CoW using sudo chattr +C path/to/data/dir before starting Subspace. This applies only to newly created files. Alternatively, use a non-CoW filesystem like ext4 as recommended above. <br/>
CoW 文件系统：避免将写入时复制 (CoW) 文件系统（如 ReFS、BTRFS、ZFS、bcachefs、HAMMER）与 Subspace 一起使用。如果使用 BTRFS，请在启动 Subspace 之前使用 sudo chattr +C path/to/data/dir 禁用 CoW。这仅适用于新创建的文件。或者，按照上面的建议使用非 CoW 文件系统，例如 ext4。



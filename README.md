# rpi5_archlinux
raspberrypi 树莓派5上安装archlinux
1.下载树莓派armv8的archlinuxarm镜像
wget 'http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-aarch64-latest.tar.gz"
2.gdisk分区 第一个分区为ef00 EFI分区 第二个分区为8300 linuxfilesystem根分区 可选swap和其他分区
3.mkfs.vfat -F 32  EFi分区 第二个分区可使用ext4或f2fs（不支持xfs）
4.bsdtar解压ArchLinuxARM-rpi-aarch64-latest.tar.gz到新系统根分区 
5.删除新系统/boot/*分区全部 将EFi分区挂载到/boot分区
6.复制树莓派系统/boot/fimeware/*到新系统/boot分区 复制树莓派系统/lib/modules/*到/新系统/lib/modules/
7.更改/boot/cmdline.txt内容 将PARTUUID换为根分区的PARTUUID（通过blkid查看）注意是PARTUUID不是UUID
8.修改/etc/fstab内容为对应的分区挂载
9.arch-chroot添加用户，更改密码，安装需要的软件(如nvim networkmanager，git,fish) 需先pacman-key --init    pacman-key --populate archlinuxarm
10.退出chroot并取消挂载 然后重启进入archlinuxarm USB或PCIE启动需要sudo raspi-config修改启动方式

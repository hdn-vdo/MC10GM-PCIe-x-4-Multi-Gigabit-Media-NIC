# MC10GM-PCIe-x-4-Multi-Gigabit-Media-NIC
10GBASE-T1  PCIe x 4 card MC10GM-PCIe x 4  Multi-Gigabit Media NIC support windows and linux

<img width="301" height="148" alt="image" src="https://github.com/user-attachments/assets/d604ae06-d90d-4995-a4f0-b0cdbf2f5d86" />

10GBASE-T1 to PCIe Gen3 x 4

2.1 Windows系统驱动安装及配置操作方法
驱动安装方法请按照如下流程：双击HDN-VDO-MC10GM-T1-xgbe-Driver-0.2.0.63-Setup.exe，默认安装即可。

 <img width="684" height="509" alt="image" src="https://github.com/user-attachments/assets/25bb1f1d-836d-4c06-9871-286ec5df0747" />

安装完成后，在网络属性里面会出现一个新的连接，即安装成功，并可以正常使用了。

 <img width="878" height="210" alt="image" src="https://github.com/user-attachments/assets/7ec3828d-5f6e-4fcd-9079-95c0292745c5" />

双击网卡图标，弹出网卡属性，再点击“配置”/“高级”，弹出设置框，点击AE T1 Speed选项即可设置速度切换。
选择AE T1 Master/Slave选项设置主从模式，选择Access VLAN即可设置VLAN.
  

2.1 Linux系统驱动安装
驱动安装方法请按照如下流程：

将安装包HDN-VDO_MC10GM_T1_Ubuntu_Driver_v2.0.2拷贝到Linux电脑的Home目录，然后打开Terminal，执行如下指令：

chmod +x hdn_xgbe_driver.sh

sudo ./hdn_xgbe_driver.sh

安装完成后，后续每次启动都会自动识别HDN-VDO MC10GM T1 Ethernet网卡。如下图所示：
 <img width="1039" height="682" alt="image" src="https://github.com/user-attachments/assets/4f66121e-ec8b-4ddb-875b-50a01561f2d1" />


可以通过ifconfig指令来检查驱动安装情况。
也可使用ethtool指令当前网卡的状态、速度及模式。
       如：sudo ethtool enp1s0



www.hdn-vdo.com

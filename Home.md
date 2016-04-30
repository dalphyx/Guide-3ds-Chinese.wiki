#### 请在操作前阅读完全部的介绍页面

**在阅读本指南之前，你必须知道3DS破解的风险：每次你修改了你的系统，都有潜在的变砖可能性。虽然变砖概率很小，但还是有可能变砖，所以请确保你完全遵循指南来操作。**

本指南是用来帮助用户来让完全没修改的3DS从使用完整原生固件变为使用基于arm9loaderhax的自制固件（自制固件几乎允许对设备拥有完全的控制权，能做到比如安装软件到桌面菜单等操作）。

**使用者有时会对自己所拥有的设备和设备名称感到困惑。可以到[这里](https://github.com/dalphyx/Guide-3ds-Chinese/wiki/%E8%AE%BE%E5%A4%87%E4%BF%A1%E6%81%AF)看下各种型号3DS的图片。**

本指南适用于欧版美版日版的10.7.0及以下的New 3DS, Old 3DS和2DS。

本指南使用arm9loaderhax，一种能让我们获得毫秒级的启动时间和接近对系统拥有完全控制权的最新最好的自制固件。arm9loaderhax的效果和Wii平台的BootMii的效果类似。使用arm9loaderhax的好处有很多，所以建议在那些依赖旧软件的系统上使用本指南（比如menuhax或rxTools）。（我们在9.2.0的升级指南中使用rxTools因为其他工具不支持非常旧的软件版本。）

本指南会带你进行以下步骤：

1. 进入HomeBrew Launcher（HBL）
1. 降级到9.2.0来使用已经在高版本被屏蔽的ARM9-kernel的漏洞
1. 降级到2.1.0来获得设备唯一的OTP
1. 恢复到9.2.0
1. 在SysNAND和真实固件中安装arm9loaderhax + CakesFW 或 Luma3DS来获得永久运行自制程序的能力

**如果正确完成本指南的操作，你将不会损失任何数据，最终会保留有所有开始操作前的数据（游戏，NNID,，存档得等都会被保留）。**

中国版，韩版，台版的设备出厂时搭载有锁闭过OTP的4.X版本系统，故这些版本的机器**不能**完全降级获得OTP来使用arm9loaderhax。

本指南的很长一段过程都是提取NAND和系统降级，多亏了3DS的龟速处理器，所以整个过程将花费**几小时**。 

C（中国）, K（韩版）, T（台版）可以暂时切换到U（美版）, E（欧版）, 或J（日版），不过这操作超出了本指南的范畴。

本指南由[@Plailect](https://github.com/Plailect)进行步骤总结确认后编写而成，软件开发由很多很好的folks在[#Cakey on Freenode](http://webchat.freenode.net/?channels=%23Cakey)完成。中文版翻译由[@dalphyx](https://github.com/dalphyx)完成。你可以到贡献页面查看所有对本指南有贡献的人，没有他们本指南将不会诞生。



Sha256Sum | Zip File
:---: | :---:
<sub>5736ec8d40303b549f11c06b3811817531e17646a91ee2bb0d94afff69cf3a4e</sub> | <sub>2.1.0E(Full).zip</sub>
<sub>95520c64f3b42a13b8bf266b86edbef9e3ec5e32643ebb6c97f846c2a2647980</sub> | <sub>2.1.0J(Full).zip</sub>
<sub>919e4423a45e019b1984ca7da341ac39282e7992fae62ea37d385b37a8ac621f</sub> | <sub>2.1.0U(Full).zip</sub>
<sub>e7fbaf4ee01b81a3c2297028ef3fddc002f6933bfd20c2453bc6137bda89e5fd</sub> | <sub>9.2.0-20E(Full)_n3DS.zip</sub>
<sub>79407686741732f90db30cd591254f1c591df2dbd9787be78a03b1aceef9f2fe</sub> | <sub>9.2.0-20E(Full).zip</sub>
<sub>9ba7bc4eeab39b484e710d7ad05bfeae3b143812d85bbe128f283a79aa1ba80b</sub> | <sub>9.2.0-20J(Full)_n3DS.zip</sub>
<sub>14c74b462f2db9ba0bdcf1060bfd89345ac9cf863a35092baadd503d6040b837</sub> | <sub>9.2.0-20J(Full).zip</sub>
<sub>38ea53d81763408178d796492d6397cfc1eae422a8a2a4b1270678e1ab30043c</sub> | <sub>9.2.0-20U(Full)_n3DS.zip</sub>
<sub>ff6e7ced330120cdc34cba4536e4ec6609653234d5414f2a727263dfabfe46a3</sub> | <sub>9.2.0-20U(Full).zip</sub>
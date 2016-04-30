为了更好的理解本指南的这部分操作和接下来将要发生的事，你必须先熟悉2个专业术语：SysNAND和RedNAND（从redirected NAND命名而来，意思是重定向过的NAND）。SysNAND这个专业名词指的是3DS设备内的物理芯片，它包含了全部系统软件，操作系统，和启动加载器（bootloader）等等（游戏，主题和已经安装的游戏的存档都会被加密并储存在你的SD卡上）。简单的对你的SysNAND进行某些操作，即使只是移除一个系统title，都会导致3DS变砖（变成跟砖头一样有用）。

正因为这个原因，我们才需要原样保持9.2.0的SysNAND。不过我们可以把他拷贝到你的SD卡的分区里，当其他自定义固件（Custom Firmware ，缩写为CFW）启动时重定向至他。用这个办法，你可以解除这两个NAND之间的关系，然后你就拥有一个完全可用的9.2.0系统，这个系统可以启动拥有最新版本固件的第二操作系统（secondary OS），第二操作系统之后将会被打伤补丁以便漏洞可以正常生效。

如果你的SysNAND坏了，你会有一个变砖后的系统。但是如果你的RedNAND坏了，你将仅仅是拥有一个变砖的RedNAND，而变砖的RedNAND可以简单的被修复。一个变砖的SysNAND只能通过焊接设备内部组件和把你的电脑上的SysNAND备份写入设备内部存储器中（或者使用arm9loaderhax）来恢复，但是变砖的RedNAND可以仅仅使用自制程序比如EmuNAND9（E9）就能从备份中恢复。

RedNAND，因为完全和你的SysNAND分离，所以可以任意升级到最新版本，以便你可以在破解的系统上玩全部的游戏。

**不幸的是，RedNAND有它自己的一些[缺点](https://www.reddit.com/r/3dshacks/comments/49qj9w/arm9loaderhax_if_you_dont_like_sysnand_permahax/d0ud80d)，这也就是为什么我们仅仅在**配置arm9loaderhax和CFW SysNAND之前需要安全地获取我们的OTP**的这个步骤中使用RedNAND，因为它更高级。**

这部分将会指导你安装RedNAND和CFW（自定义固件）到你的SD卡和设备中，然后格式化其中一个NAND来解除他们之间的关系。

注意EmuNAND和RedNAND这两个专业术语指的是一个[概念](http://3dbrew.org/wiki/NAND_Redirection)的2个略微不同的实现方案。

#### 需求

* [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* 最新版[EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* 最新版[TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* 最新版[Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)

#### 步骤

1. Copy both `slot0x11key96.bin` and `slot0x25keyX.bin` to the root of your SD card
2. Copy the `Luma3DS.dat` file, the `3ds` folder, and the `luma` folder from the Luma3DS zip to the root of your SD card
1. Copy and merge the `3ds` folder from the EmuNAND9 zip to the root of your SD card
2. Copy the `TinyFormat` folder from the TinyFormat zip to the `/3ds/` folder on your SD card
3. **Backup every file on your SD card to a folder on your computer, all files will be deleted in the next step**
4. Reinsert your SD card into your 3DS, then get into the Homebrew Launcher through the entrypoint of your choice
5. Open EmuNAND9 **(This can sometimes take a few tries - if you still can't get it to work after quite a few, you can rerun the downgrade to make sure everything worked properly)**
6. Select the "Complete RedNAND setup" option
9. Ignore the `starter.bin` prompt and press A to continue
9. Confirm and wait for it to finish
8. Press Select on the main menu to eject your SD card
9. Put your SD card in your computer, then copy all your files back into it
10. Reinsert your SD card into your 3DS, then press Start to reboot
11. Get into the Homebrew Launcher through the entrypoint of your choice
12. Open Luma3DS
14. Activate "Show current NAND in System Settings"
15. Press Start to boot RedNAND (you must launch Luma3DS from the Homebrew Launcher every time you want to boot RedNAND)
13. If you boot into the home menu, you have successfully launched RedNAND
16. Reboot into SysNAND and get into the Homebrew Launcher through the entrypoint of your choice (menuhax will always launch the Homebrew Launcher from SysNAND)
17. Open TinyFormat
18. Press Y to format your SysNAND (Don't worry, everything is still saved on RedNAND)
19. Go through initial setup without linking your Nintendo Network ID, you want it to remain linked only to RedNAND to prevent issues
19. Reinstall menuhax on SysNAND as the format will have removed it
14. Boot RedNAND
14. Open System Settings
13. **If you do not see "Emu" in front of the version number, then you are not on RedNAND. DO NOT UPDATE, FIND WHAT WENT WRONG**
10. Update your **RedNAND** to the latest version using system settings (**Once you exit System Settings / Data Management you will be returned to SysNAND, make sure to enter back into RedNAND before updating!**)
15. As your 3DS is setup right now, you must launch Luma3DS from the Homebrew Launcher every time you want to boot RedNAND; by the end of the guide you will boot into CFW SysNAND by default instead of SysNAND

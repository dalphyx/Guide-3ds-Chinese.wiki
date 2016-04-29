+ <a name="faq_latestfw" />**Q:** 我的固件版本是最新的, 我的设备能破解么？    
  **A:** 正常的回答是不行的，不过只要你有兼容的游戏，最新版本（10.7.0）是可以破解的。

+ <a name="faq_updatecfw" />**Q:** 我怎么更新CakesFW和Luma3DS？     
  **A:** 通常你只要拷贝最新版本的文件到你的SD卡然后覆盖旧文件就行，不过这两个软件的更新日志可能会包含额外的操作步骤。

+ <a name="faq_rednand" />**Q:** RedNAND和EmuNAND有什么不同？   
  **A:** RedNAND和EmuNAND都是不同类型的[NAND redirection](http://3dbrew.org/wiki/NAND_Redirection)，不过二者背后的处理方式有些小区别。使用RedNAND替换EmuNAND最主要的好处在于不管SysNAND芯片的容量多大，RedNAND将**总是**使用设备提供的最小[NAND size](https://github.com/Plailect/Guide/wiki/NAND-Size)。比如， 一个拥有1.8GB内部NAND芯片的New 3DS用户只需要1.2GB来进行全部RedNAND 备份。

+ <a name="faq_gatewaysky" />**Q:** 我听说这些东西我需要花钱买（Gateway，Sky3DS等), 我需要这些么？  
    **A:** 不需要。 arm9loaderhax是一种更加高级的加载hax的方式，他能在设备启动初期就运行，并且带来很多可能性，比如加载真实的自制固件。

+ <a name="faq_need" />**Q:** 我需要准备什么来完成此指南   
  **A:** 本指南能完全使用免费软件和**(如果你的系统版本是10.6.0或10.7.0)**一个兼容游戏比如**([Ocarina of Time 3D](http://www.nintendo.com/games/detail/the-legend-of-zelda-ocarina-of-time-3d-3ds)加上[PowerSaves Pro](http://www.amazon.com/dp/B00IVJ1M7M/)或已破解的3DS两个中的一个)**或**([Cubic Ninja](http://www.amazon.com/dp/B004SG211I) (不需要额外操作就能使用))**或者**([Pokemon Super Mystery Dungeon](http://www.amazon.com/dp/B00YC7DZP4)加上[PowerSaves Pro](http://www.amazon.com/dp/B00IVJ1M7M/)或已破解的3DS两个中的一个)**来完成。   
    **注意: 如果你使借助游戏来破解，在10.6.0/10.7.0你必须使用游戏进入HomeBrew Launcher（HBL）而不是使用browserhax或menuhax。 当完成最初的9.2.0降级后，你就不再需要游戏来完成剩下的步骤了。**

+ <a name="faq_risky" />**Q:** *How risky is hacking my console?*    
  **A:** Bricks are now *basically* impossible unless you ignore/circumvent all safety checks.

+ <a name="faq_piracy" />**Q:** *Can I pirate games with this?*    
  **A:** Yes.

+ <a name="faq_piracy_online" />**Q:** *Can I play online with pirated games without getting banned?*    
  **A:** If you installed the CIA file, you won't get banned. If you are using a flashcart, you might be.

+ <a name="faq_piracy_header" />**Q:** *Do I need this thing I heard about called a private header?*    
  **A:** Those are only needed for flashcarts, not CIA installed games.

+ <a name="faq_homebrew" />**Q:** *Can I run awesome homebrew and emulators with this?*    
  **A:** Yes! Custom Firmware not only enables the Homebrew Launcher, but it also will give you hacks on all versions, which means you keep it forever, even with updates.

+ <a name="faq_regionfree" />**Q:** *Can I use this to play games from other regions?*    
  **A:** Luma3DS supports Region Free patches, which enables users to install games from any region without any extra modification or steps.

+ <a name="faq_arn2cakes" />**Q:** *How do I switch from the old guide to Updated SysNAND + CakesFW / Luma3DS?*    
  **A:** Just restore your SysNAND from a pre-arm9loaderhax SysNAND backup and follow all of Part 5.

+ <a name="faq_updates" />**Q:** *Is it safe to update CFW SysNAND?*    
  **A:** Yes, but if you are feeling apprehensive you can wait until there is confirmation it works.

+ <a name="faq_support" />**Q:** *Where should I go for support?*    
  **A:** For support, contact me or any other channel operator at [#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4).

+ <a name="faq_le4gbsd" />**Q:** *Can I do this with a 4GB (or smaller) SD card?*    
  **A:** You might be able to make do with 4GB, but any smaller is pushing it, because the emuNAND itself will take up about 1GB of your card and NAND backups are large. You may have to unmount your SD to transfer files to or from your computer more frequently than the guide instructs. Do so at your own risk.

+ <a name="faq_ge128gbsd" />**Q:** *Can I use a 128 GB (or larger) SD card?*    
  **A:** Yes, but some users have reported slowdowns when using such large sizes. Note that you cannot format the card with exFAT; you need to format it with FAT32.

+ <a name="faq_movesd" />**Q:** *How do I move to a new SD card at the end of this?*    
  **A:** Just copy all the files to the new SD card.

+ <a name="faq_NNID" />**Q:** *Can I keep my NNID?*    
  **A:** If you start with an NNID and follow every step, you will end up keeping your NNID at the end.

+ <a name="faq_systransfer" />**Q:** *What about System Transfers?*    
  **A:** Once you have completed the guide, you can system transfer to and from an arm9loaderhax'd 3DS or 2DS exactly like you would a regular stock console (you will lose any non-legitimate games/themes/DLC in the transfer; saves will stay even for games that are lost).

+ <a name="faq_nopc" />**Q:** *Can I do this without a computer (e.g. an Android phone)?*    
  **A:** You may be able to complete up to part 3 of the guide (getting emuNAND running). However, part 4 as of now requires a computer to inject FBI into Health & Safety.

+ <a name="faq_problem" />**Q:** *Help! Something bad happened and now I cannot boot...*    
  **A:** Please look at the [[troubleshooting guide|Troubleshooting]].

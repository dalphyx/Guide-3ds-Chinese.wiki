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

+ <a name="faq_risky" />**Q:** 破解有多大风险？     
  **A:** 现在变砖**基本上**不可能了，除非你忽略或者绕过了所有的安全性检查。

+ <a name="faq_piracy" />**Q:** 我们在破解设备上使用盗版软件么？    
  **A:** 可以。

+ <a name="faq_piracy_online" />**Q:** 我能玩联网的盗版软件而不被ban么？  
  **A:** 如果你安装了CIA，你就不会被ban。如果你用flashcart，你可能就会被ban。

+ <a name="faq_piracy_header" />**Q:** 我需要一个叫私有头文件的东西么？     
  **A:** 只有flashcarts需要私有头文件，CIA安装的游戏不需要。

+ <a name="faq_homebrew" />**Q:** 我能在破解设备上运行自制软件和模拟器么？     
  **A:** 可以！A9LH自制固件不仅可以使用Homebrew Launcher（HBL）并且还给你一个全版本下的漏洞。这意味着你的设备将永远拥有这个漏洞，即便系统升级了。

+ <a name="faq_regionfree" />**Q:** 我能跨区玩游戏么？    
  **A:** Luma3DS支持跨区，它可以让你不需要额外的调整就能安装任何区域的游戏。

+ <a name="faq_arn2cakes" />**Q:** 我怎么从旧版本升级到SysNAND + CakesFW / Luma3DS？    
  **A:** 只要从pre-arm9loaderhax SysNAND恢复SysNAND然后操作一遍Part 5。

+ <a name="faq_updates" />**Q:** 升级CFW SysNAND安全么？       
  **A:** 安全，不过如果你担心的话可以等到完全确认安全后再升级。

+ <a name="faq_support" />**Q:** 我该去哪里求助？    
  **A:** 求助的话，联系我或者联系其他在[#3dshacks on Rizon IRC](https://qchat.rizon.net/?channels=3dshacks&uio=d4)的频道管理员。

+ <a name="faq_le4gbsd" />**Q:** 我能使用4GB以下大小的SD卡来进行A9LH破解么？      
  **A:** 你可以使用4GB的卡，不过更小容量的就不推荐了。因为emuNAND本身就会占用将近1GB的空间，并且NAND的备份比较大。你可能需要频繁的把你SD卡上的文件传到电脑上，你自己想清楚风险后再做。

+ <a name="faq_ge128gbsd" />**Q:** 我能使用128GB或者更大的SD卡么？     
  **A:** 可以，不过有些人报告说使用这么大的卡会很卡。注意这么大的卡你不能以exFAT来格式化，你需要以FAT32来格式化你的卡。

+ <a name="faq_movesd" />**Q:** 破解完我怎么换张卡？      
  **A:** 只要拷贝旧卡所有的文件到新卡就行。

+ <a name="faq_NNID" />**Q:** 我能继续使用NNID么？       
  **A:** 如果你破解开始时设备上有NNID，正确完成全部步骤破解成功后，最终你的设备还会保留破解开始时的NNID。

+ <a name="faq_systransfer" />**Q:** 系统传输会怎样？     
  **A:** 当你按照全部步骤成功完成破解，你可以和A9LH破解过的3DS或2DS互相传输就像和原生固件的设备传输一样（传输过程中不合法的游戏主题和DLC都会丢失，存档将会保留即便存档对应的游戏已经丢失）。

+ <a name="faq_nopc" />**Q:** 没有电脑可以操作么 (比如身边有台安卓手机)？  
  **A:** 你最多可以完成到part 3（让emuNAND运行）。然而，目前你需要电脑来完成part 4的FBI注入Health & Safety步骤。

+ <a name="faq_problem" />**Q:** 求助！大事不好，我现在设备不能启动了！     
  **A:** 请看[[troubleshooting guide|Troubleshooting]]。

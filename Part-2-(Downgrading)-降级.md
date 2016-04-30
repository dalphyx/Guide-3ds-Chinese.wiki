本指南的这部分内容将带你完整的过一遍使用PlaiSysUpdater降级到9.2.0的步骤（9.2.0是最后一个能让我们对系统进行完全控制的版本）

这个版本的PlaiSysUpdater （兼容大于9.2.0版本的系统）使用一个不稳定的漏洞，所以可能会反复尝试来加载按钮提示（button prompts）

如果在降级过程中PlaiSysUpdater程序崩溃了（偶尔会发生这种情况），你可以按电源键关机。此时你的设备将会处在一种称作局部降级（partial downgrade）的状态，或者称为妖机，妖机无法恢复。

虽然妖机的系统会显示系统版本为9.2.0，但是你的降级并没有完全成功。你需要从头开始再次降级来安装那些之前没有被安装的文件。只要你使用推荐的PlaiSysUpdater版本，Browserhax依然可以在妖机下生效。

**你必须使用对应你机器区域的正确安装包进行降级，否则你的3DS会变砖**

#### 需求

* 可以启动的HBL (比如menuhax)
* 最新版的[PlaiSysUpdater](https://github.com/Plailect/PlaiSysUpdater/releases/)
* 最新版的[EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* 对应你设备和区域的9.2.0系统固件包：
 +    [New 3DS 9.2.0 - EUR](https://mega.nz/#!F4U32b4B!tPhl3G0HEmzg5Pd5zQ29ndf1icQqU_LBoogygSL13EY
) ([Mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDOWpMTWdybzF3TUU))    
 +    [New 3DS 9.2.0 - JAP](https://mega.nz/#!VxcF3TIK!Bm5LgFxo5V4Nepe9ZlWnx7bichE1V7p7pR_HqwimU5M
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDU2plUWwxa2gtV0E/view?usp=sharing))    
 +    [New 3DS 9.2.0 - USA](https://mega.nz/#!gslWiIoK!SF7uFk9rzWTK6oitCDoeAdvphcCzhKWsnTAMXw7zwOU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDbEV2aTRjb1oxekE/view?usp=sharing))        
~    
 +    [Old 3DS or 2DS 9.2.0 - EUR](https://mega.nz/#!xh0wCRYQ!AaxVlej5jG4YPthojiI403alEtYfrkqq4FfdTy10EcU
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDT0oxaGxPSmJ5Rlk/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - JAP](https://mega.nz/#!dxMUgTDL!sWvpVP4yWL_H66sOMG9VCJh3xMGG0_GgaX22gTpRE24
) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDNnNrXzh4UlFPNzQ/view?usp=sharing))    
 +    [Old 3DS or 2DS 9.2.0 - USA](https://mega.nz/#!VsMTFDIR!-TfpWoCcCNEky-EfWHFDb1Cf6Ob0VJL0oF01J2YD2Cs) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRVY4YWVsMjVqTkU/view?usp=sharing))

#### 步骤

**如果你的系统已经是9.2.0-20, 直接跳到第18步。**

1. 复制下载下来的PlaiSysUpdater zip压缩包里的 `3ds` 文件夹并覆盖到你SD卡的根目录
2. 复制下载下来的EmuNAND9 zip压缩包里的 `3ds` 文件夹并覆盖到你SD卡的根目录
3. 删除你的SD卡内有名为`updates`的文件夹
4. 复制下载下来的9.2.0固件压缩包里的`updates`文件夹并覆盖到你SD卡的根目录
5. 电脑上弹出你的SD卡并插入3DS
6. 启动设备进入HBL（如果之前的part 1做过，这个时候你可以按方向键来启动HBL）
7. 打开PlaiSysUpdater
8. 如果你没看到按键相关的提示，关机再开机试试（可能需要试好几次）
9. 如果你看见按键提示了，继续下面的操作
10. 按Y键降级到9.2.0
11. 稍等，不要碰任何东西就算你的设备看起来死机了
12. 如果过了30几秒还是这样，你可以安全重启再试一遍
13. 如果你安装前就报错，重启再试试（可能要试好几次）
14. 如果你安装过程中报错了，请看之前的妖机相关的内容
15. 如果你在 "Rebooting in 10 seconds"这行字这里卡住了十秒钟以上的时间，可以安全重启
16. 如果你降级后黑屏了 [看看这个故障解决](https://github.com/dalphyx/Guide-3ds-Chinese/wiki/%E6%95%85%E9%9A%9C%E8%A7%A3%E5%86%B3#ts_sys_down)
17. 当你已经正确重启设备了，随便更换一个主题然后再更改回来，这步会把老版本的menuhax移除
18. 重新使用browserhax和HBL安装menuhax （你没必要重新设置，只要在menuhax_manager里直接点安装就行）
19. 到系统设置里查看一下，此时你的系统应该是9.2.0
20. 随便你选哪种方法进入HBL（比如使用menuhax）
21. 打开EmuNAND9 **（有时可能需要你多试几次）**
22. 进入EmuNAND Manager Options，然后备份SysNAND到`sysNAND.bin`文件
23. 在主菜单按select键弹出你的SD卡
24. 把SD卡插入电脑，拷贝SD卡上的`sysNAND.bin`文件到一个安全的地方并备份到多个地方，之后如果操作不当的话，这个备份将会拯救你的砖机**（你的`sysNAND.bin`备份文件大小应该匹配[这个页面](https://github.com/dalphyx/Guide-3ds-Chinese/wiki/NAND%E6%96%87%E4%BB%B6%E5%A4%A7%E5%B0%8F)里所列出的数据。如果不匹配，你应该删掉这个`sysNAND.bin`并重新制作一个新的`sysNAND.bin`备份文件）**
25. 如果你的`sysNAND.bin`确认备份好了，你可以删除SD卡上的`sysNAND.bin`文件
26. 把SD卡插入3DS，然后按Start键重启设备
Homebrew Launcher（自制系统启动器，一般简称为HBL）有许多不同的进入点（entrypoints）和启动的方式。最普遍的是通过browserhax（浏览器漏洞），browserhax可以使用系统内置的浏览器来启动HBL并借此来安装menuhax，menuhax可以让你在设备启动时系统剩下的处理部分开始之前通过按住一个按键来启动HBL。

如果你的系统版本在9.0.0和9.8.0之间，你可以继续遵循本指南，不过你可以跳过一开始的更改日期时间的步骤。

如果你的系统版本在9.9.0和10.5.0之间，你应该照本指南写的进行操作。

如果你的系统版本在10.6.0和10.7.0之间，你可以[在这里](http://smealum.github.io/ninjhax2/)看下ninjhax（需要方块忍者这款游戏），
或者[在这里](https://github.com/yellows8/oot3dhax)看下oot3dhax（需要时之笛3D + powersaves或一台拥有HBL的3DS这两者中的一个），
或者[在这里](https://smd.salthax.org/)看下supermysterychunkhax（需要口袋妖怪超不可思议的迷宫 + powersaves或一台拥有HBL的3DS这两者中的一个）。Browserhax和menuhax在10.6.0版本中已经被修复了所以无法使用。

如果你的系统版本低于9.0.0，你可以[在这里](https://github.com/Plailect/Guide/wiki/9.2.0-Update)看到升级到9.2.0-20的步骤，低于9.0.0以下的系统不支持Browserhax。

如果你选择使用游戏来破解，在10.6.0/10.7.0你需要借助游戏进入HBL而不是使用browserhax或者menuhax。当你完成9.2.0的降级后，你就不需要再借助游戏来完成剩下的步骤了。

#### 需求

+ The Homebrew [Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)（自制软件整合包）
+ 可以有效联网的3DS

#### 步骤

1. 拷贝下载下来的`starter.zip`里的`starter`文件夹到你的SD卡根目录，然后把SD卡插入3DS
2. 打开更换主题的菜单，换主题到其他主题，然后再改回来。这将初始化我们需要的主题数据
3. 打开系统设置
4. 更改时间到`January 1, 2000`（2000年1月1日）
5. 更改时间到00:00
6. 打卡浏览器，然后尽可能快的进入浏览器设置
7. 滚动到底部然后尽量快的初始化储存数据（Initialize Savedata，也有可能叫Clear All Save Data）
8. 浏览器输入网址`http://yls8.mtheall.com/3dsbrowserhax_auto.php`并进入（如果你看到了一个滑块，放大这个滑块，然后在屏幕上点击滑块的最右端，一次不成功的话你需要多试几次）
9. 这时你的设备将会加载homebrew menu
10. 打开 menuhax_manager程序
11. 按A键来安装（Press A to install），安装期间可能会显示一些错误信息，不过只要最后看到"Success" 就没事
12. 回到menuhax_manager主菜单，然后选择"Configure/check haxx trigger..."
13. 按A键继续，然后选择"Type1"
14. 按住方向键down，然后点击触摸屏，本指南推荐你使用这个按键（指点击触摸屏）因为他不会和后续使用的工具相冲突
15. 回到menuhax_manager主菜单，按B按键，然后按Start键返回到HBL
16. 使用start键重启设备
17. 你现在可以在系统启动时按住方向键down来运行自制程序菜单（homebrew menu）了

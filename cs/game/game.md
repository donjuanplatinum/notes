# 游戏环境
## Wine
### 创建新环境
```shell
  export WINEPREFIX=~/wine/software winecfg
  WINEARCH=win32 WINEPREFIX=~/.wine32 winecfg # 32位
  WINEPREFIX=... LC_ALL=zh_CN.UTF-8 winecfg # 中文
```

### 注意事项
一般最好把dxvk和vkd3d装上 除了特殊游戏
其次Fonts可以从windows复制
gstream相关库最好都装好
## 游戏
### 小兵步枪
在rwr_config.exe中修改显示为 ~OpenGL~ 然后关闭全屏  否则会导致游戏显示异常

### 美少女万华镜-雪女
设置中选择全屏

打开Win32api模式
### 上古卷轴5
#### 闪烁问题
安装dxvk
#### 声音问题
安装xact

### 生化危机
最好不开dxvk

### Elden Ring
艾尔登法环需要EAC 及 vkd3d

EAC可以通过Lutris的EAC或者在 `glibc` 的编译选项里打开hash-sysv-compat

### Minecraft
服务器jvm启动参数
```shell
  -Xms4G
  -Xmx8G
  -XX:+UseG1GC
  -XX:+ParallelRefProcEnabled
  -XX:MaxGCPauseMillis=200
  -XX:+UnlockExperimentalVMOptions
  -XX:+DisableExplicitGC
  -XX:+AlwaysPreTouch
  -XX:G1NewSizePercent=30
  -XX:G1MaxNewSizePercent=40
  -XX:G1HeapRegionSize=8M
  -XX:G1ReservePercent=20
  -XX:G1HeapWastePercent=5
  -XX:G1MixedGCCountTarget=4
  -XX:InitiatingHeapOccupancyPercent=15
  -XX:G1MixedGCLiveThresholdPercent=90
  -XX:G1RSetUpdatingPauseTimePercent=5
  -XX:SurvivorRatio=32
  -XX:+PerfDisableSharedMem
```

Client
```
-XX:+UseG1GC -Xmx8G -Xms8G -Dsun.rmi.dgc.server.gcInterval=600000 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32
```
### cdda大灾变
不知为何 gentoo的cdda会提示ncurses错误
所以使用chroot一个archlinux环境游玩
同时复制/usr/share/locales/zh_CN 到arch 里面有cdda的中文
## Melonloader
MelonLoader是Unity游戏使用的第三方Mod加载器

比如Muse Dash/舞萌就可以用.

工作流程为:

```
Muse Dash.exe -> Unity RT -> MelonLoader
                                -> Mono /IL2CPP
```

对于Unity的介绍 请看`dbg/dotnet.md`


> **注意 如果游戏是wine运行的windows游戏 那么你仍然应该使用linux的melonloader并在wine环境变量加入**

```
WINEDLLOVERRIDES="version=n,b" %command%
```

这是因为 wine有一套windows dll的**兼容实现**, 这里 `version = n,b`代表 native优先 否则回退到wine的builtin.

因为MelonLoader有自己的`version.dll`,所以我们不应该使用wine的兼容实现

然后注意 我们需要安装donet runtime 6.0 但是wine默认会去用我们linux的 所以我们需要用环境变量取消掉系统的.

```
env -u DOTNET_ROOT -u DOTNET_ROOT_X64 -u DOTNET_ROOT_X86 -u COREHOST_TRACE WINEDLLOVERRIDES="version=n,b" %command%
```

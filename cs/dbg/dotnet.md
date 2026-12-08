# Dotnet
很多程序会用到DotNet相关的工具.

比如大部分的Unity游戏 比如`喵斯快跑` 很多的GalGame.

所以我们会重点介绍一下Unity.

## Unity

Unity大概分为三层:

1. 游戏逻辑层(C#)
2. 运行时层(Mono/IL2CPP)
3. Unity引擎自身(C++)

其中Mono与IL2CPP是Unity的两种常见的**脚本后端**.

- Mono: C#编译为IL 然后由mono rt执行
- IL2CPP: C#编译成IL 然后转换为C++ 然后编译成机器码

Mono游戏通常可以找到`Assembly-CSharp.dll` 大概率在: `游戏名_Data/Managed/Assembly-CSharp.dll` 然后通过`ILSpy`等工具反编译.

IL2CPP则稍微麻烦一些 它通常有`GameAssembly.dll`与`global-metadata.dat`.

我举几个具体游戏的例子: 比如《懒惰的怪兽公主不想工作》

`KaijuPrincess/KaijuPrincess_Data/Managed/Assembly-CSharp.dll` 这就是典型的Mono.

比如《喵斯快跑》 

`Muse Dash/GameAssembly.dll`

`Muse Dash/MuseDash_Data/il2cpp_data/Metadata/global-metadata.dat` 这就是典型的IL2CPP.


### MelonLoader
MelonLoader专门用于Unity游戏.

- 用于将IL2CPP构造出类似Mono的`Assembly-CSharp.dll` 以进行分析
- 用于加载自定义mod

比如Muse Dash 我们使用MelonLoader运行一次后 可以找到构造出的`Assembly-CSharp.dll`

`Muse Dash/MelonLoader/Il2CppAssemblies/Assembly-CSharp.dll`

通过ILspy我们可以找到与Steam相关的函数与method:

- `Il2Cpp.SteamManager.dlcHasMusePlus`
- `Il2Cpp.SteamManager.DLCVerify`

这些就是看有没有买DLC的

我们可以编写MelonLoader的proxy直接覆盖

[Uploading README.md…]()
# SWF 封包器（图形版）

把 Flash 游戏 `.swf` 打包成**单个可双击运行的 EXE**。图形界面，**零 Python 依赖**
（直接调用 Windows 自带的 C# 编译器 csc.exe），支持**批量打包**和**自定义图标**。

## 原理（和命令行版一致）

生成的 EXE 内嵌两样东西（gzip 压缩）：
- Flash 播放器（`flash播放器.exe`）
- 你的 `.swf` 游戏

运行时把两者释放到 EXE 同目录、用播放器打开 SWF、退出后自动清理。
所以打出来的游戏 EXE 是独立单文件，目标机器无需装 Flash / Python / .NET 运行库
（.NET Framework 4.x 是 Windows 自带的）。

## 用法

1. 双击 `SWF封包器.exe`
2. **Flash 播放器**：默认自动找同目录的 `flash播放器.exe`，也可浏览选择
3. **待打包 SWF 列表**：点【添加文件】选一个或多个，或【添加文件夹】整目录导入
4. **输出目录**：留空=生成在各 SWF 同目录；也可指定统一目录
5. **程序标题**：可选，默认用 SWF 文件名
6. **图标(.ico)**：可选，选了就把它做成每个输出 EXE 的图标
7. **压缩资源**：默认开（体积更小）
8. 点【开始打包】，下方进度条 + 日志显示每个结果

## 文件

```
SWF封包器.exe    图形程序（已内嵌 launcher.cs，单文件即可运行）
SwfPack.cs       图形程序源码
launcher.cs      运行时启动器源码（被内嵌进 exe，编译游戏时用）
app.ico          程序图标
SWF封包器源码说明.txt
```

## 命令行版（原粉丝工具）

原 `swf封包exe` 目录里的 `swf2exe.py` 是命令行版，需要 Python；
本图形版把同样的逻辑做成了免依赖的 EXE，且多了批量 + 图标选择 + 进度界面。

## 编译本工具（重新生成 exe）

```
csc /target:winexe /out:SWF封包器.exe /win32icon:app.ico ^
    /resource:app.ico,app.ico /resource:launcher.cs,launcher.cs ^
    /r:System.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll SwfPack.cs
```

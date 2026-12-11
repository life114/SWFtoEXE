<img width="2220" height="1280" alt="eed2a33f3852e7c2748183bbe14b3504" src="https://github.com/user-attachments/assets/45f40c45-838d-4920-8826-3e4334aee562" />
<img width="2196" height="1280" alt="53cd1f491d783734a3173c9b984bb278" src="https://github.com/user-attachments/assets/1e3a702d-ace4-421e-92fa-804b48d111ad" />
# SWF 封包器（图形版）

把 Flash 游戏 .swf 打包成单个可双击运行的 EXE。图形界面，零 Python 依赖
（直接调用 Windows 自带的 C# 编译器 csc.exe），支持批量打包和自定义图标。

## 原理

生成的 EXE 内嵌两样东西（gzip 压缩）：Flash 播放器 + 你的 .swf。
运行时释放到 EXE 同目录、用播放器打开 SWF、退出后自动清理。
打出的游戏 EXE 是独立单文件，目标机器无需装 Flash / Python / .NET 运行库。

## 用法

1. 双击 SWF封包器.exe
2. Flash 播放器：默认自动找同目录 flash播放器.exe，可浏览选择
3. 待打包 SWF：【添加文件】多选，或【添加文件夹】整目录导入（批量）
4. 输出目录：留空=各 SWF 同目录；可指定统一目录

# Mochi · 糯米桌宠

用照片制作 3D 小人，给每只角色写人设，让它们在桌面上散步、打招呼、跳舞或一起看风景。

## 下载 1.0.0

- [Windows x64 安装版](https://github.com/liamshanlicheng2025/mochi-desktop-downloads/releases/download/v1.0.0/Mochi-Setup-x64.exe)
- [Windows x64 免安装版](https://github.com/liamshanlicheng2025/mochi-desktop-downloads/releases/download/v1.0.0/Mochi-Portable-x64.zip)

推荐 Windows 11 x64，使用 .NET Framework 4.8。当前版本未做数字签名，Windows 可能提示未知发布者。请核对下载来源和发布页的 SHA-256 校验值。

安装版仅为当前用户安装。请保留安装包，需要卸载时先从系统托盘退出桌宠，再运行同一安装包，选择「卸载桌宠」。免安装版请解压后双击 Mochi.exe。

## 上手

1. 点「新朋友」，输入名字，拖入有权使用的 JPG 或 PNG 正面半身照。选择人脸或手动框选。照片在本机分析，不保存原图。程序根据特征生成风格化形象，相似度受角度和光线影响，可手动调整。
2. 在「人设画像」中输入性格描述并点击「生成画像」。默认使用本地规则，也可自行配置本机 Ollama 文本模型。
3. 点击「全部到桌面」。右键桌宠可选择动作、互动伙伴，双击托盘图标可重新打开工作室。右键托盘图标可以退出全部桌宠。
4. 角色参数、台词和人设文本存放在 %LOCALAPPDATA%\MochiDesktop。卸载会保留存档。导出的角色卡包含人设文本，转发前请检查。

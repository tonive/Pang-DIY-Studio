# Pang-DIY Studio

在 Windows 上设计适用于 DJI Mic Mini 2 的磁吸面壳。导入图片、SVG 或文字，调整构图和颜色，在本地生成多色 3MF。无需登录，作品保存在自己的电脑上。

## 下载与安装 · 0.37.0 公开测试版

**[下载 Windows x64 安装包（117.65 MB）](https://github.com/tonive/Pang-DIY-Studio/releases/download/v0.37.0/Pang-DIY-Studio-Setup-0.37.0-x64.exe)** · [版本说明](https://github.com/tonive/Pang-DIY-Studio/releases/tag/v0.37.0) · [SHA-256 校验文件](https://github.com/tonive/Pang-DIY-Studio/releases/download/v0.37.0/Pang-DIY-Studio-Setup-0.37.0-x64.exe.sha256)

1. 下载文件名以 `.exe` 结尾的安装包。GitHub 自动生成的 Source code 压缩包只含本仓库的文档。
2. 如已安装旧版，先保存作品、备份重要文件并关闭程序。双击安装包，按提示完成安装。
3. 打开桌面上的 **Pang-DIY Studio**。本版未使用 Windows 发布者证书签名，系统可能提示未知发布者。请核对下载来源和文件摘要，有疑问时先不要运行。

<details>
<summary>如何核对安装包</summary>

打开下载文件所在的文件夹，在空白处右键选择“在终端中打开”，在 PowerShell 中执行

```powershell
Get-FileHash -Algorithm SHA256 .\Pang-DIY-Studio-Setup-0.37.0-x64.exe
```

结果应与下方数值一致，大小写不限。

```text
ebea67a6d92480ba84e32d06e662af5ff3f8336b3fc46fdff947e20defa0f6bd
```

</details>

## 从空白面壳开始

1. 打开工作台，选择「面壳编辑」。软件已内置定型底座。
2. 导入图案，调整位置和大小，确认分色后保存作品。
3. 查看打印检查和分层预览。导出 3MF，在切片软件中选择正确的打印机和耗材，核对首层图案及背面定位环。

想一次打印多个面壳，请从「更多 → 多作品同盘」选择已保存的作品。每盘最多 4 款、9 件，含底色最多 4 种颜色。

## 图片与打印设置

- **透明背景**。在「图片修改」中打开图片，点选要移除的背景，误删时使用恢复工具。确认轮廓后转为 SVG 并进入面壳编辑。
- **颜色与细节**。先确认打印用色。若提示细线风险，请查看高亮区域，可放大图案或局部调整。建议保留原图，对比后再决定是否采用修复结果。
- **切片软件**。拓竹 H2D 工程使用 0.4 mm 喷嘴、0.08 mm 层高，默认关闭支撑。创想三维、爱乐酷和其他品牌使用通用分色 3MF，需在自己的切片软件里确认机型、工艺和材料映射。其他品牌尚未逐一实机验证。
- **底座**。外形为 26 × 26 mm，壳体 3 mm，含背面定位环总高 3.85 mm。新作品图案默认嵌入 0.60 mm。

## 使用提示

- 工具栏显示「旧底座」时，请先选择「更多 → 用定型底座另存」，保留原作品。
- 软件的分层预览不能代替打印机切片。请先试打一件并检查安装效果。
- 本项目为独立创作工具，与设备厂商无隶属关系。

## 问题反馈

本版程序内部分入口仍显示内部测试字样，更新和反馈链接可能指向私有开发仓库。遇到 404 时，请通过[公开发布页](https://github.com/tonive/Pang-DIY-Studio/releases)手动更新。

请在[问题反馈区](https://github.com/tonive/Pang-DIY-Studio/issues)中提供软件版本、Windows 版本、操作步骤、预期效果和实际结果。打印问题请附打印机型号、切片软件和喷嘴直径。反馈内容公开可见，请遮挡姓名、文件路径等个人信息，避免上传私人作品。


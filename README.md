# BezelSwitch（GBA DS 遮罩切换）

适用于 BananaOS（Anbernic RG DS Plus 1024×768）的 GBA DS 边框遮罩切换工具。

## 功能特点
- 内置 8 套 1024×768 GBA DS 边框遮罩，支持下屏实时预览与一键切换
- 支持方向键 / 摇杆 / 电容触屏操作，顶部右侧按钮支持从 `/data/*.zip` 导入自定义遮罩包
- 后续将作为独立应用上架 BananaOS 中文区商店

## 操作说明
- 方向键 / 触屏：选择遮罩
- `A` / 确认：应用当前遮罩
- `B` / 返回：退出
- 顶部右侧按钮：打开本地遮罩包导入器（扫描 `/data/*.zip`）

## 目录结构
- `app.py`：主程序（基于 Linux DRM/KMS 下屏直绘）
- `launch.sh`：启动脚本
- `assets/`：预烘焙预览与 UI 资源
- `bevels/`：8 套 GBA DS 遮罩原图
- `VERSION`：版本号

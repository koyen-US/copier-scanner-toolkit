# Panasonic KV-S5055C — 高速/中速馈纸扫描仪（ADF）官方驱动清单

> 品牌：Panasonic｜型号：KV-S5055C｜整理：2026-12-26｜只收官方链接，不转载驱动文件。下载前核对机身铭牌全名（含 II / W / C / CW 等后缀），后缀不同驱动/固件可能不通用。

## 类型与速度
- A3 馈纸双面，75ppm/150ipm（纵向）至90ppm/180ipm（横向200dpi），200页 ADF
- 馈纸式（ADF）双面扫描为主；速度为厂商口径（多为 A4/Letter、200–300dpi），实际受分辨率、彩色模式、PC 与接口影响。

## 耗材
- Roller Exchange Kit KV-SS039；清洁纸 KV-SS03（已停产标注）
- 常见故障先查：搓纸轮打滑（不进纸）、分离轮老化（双张）、玻璃/滚轮脏（竖线、歪斜）。更换后在驱动/维护工具里清零计数（如有）。

## 官方驱动 / 支持页
- 官方耗材页：https://docs.connect.panasonic.com/office/products/scanner/options_consumable/ ；下载总页：https://docs.connect.panasonic.com/pcc/support/scanner/download.html
- 安装顺序：先装官方驱动/全套包，再连接 USB/网络；旧驱动先卸载并重启。不要用第三方驱动站的打包包。

## Windows 11 注意点
- TWAIN 包含 KV-S5055C 且列 Win11；打印器墨盒 KV-SS021 为选配耗材。
- 通用：Win11 64 位优先；Arm 版 Windows 多数扫描驱动不支持；第三方采集软件需确认 TWAIN/ISIS 位数（32/64）与驱动一致。

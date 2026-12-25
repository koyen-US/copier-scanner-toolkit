# Fujitsu fi-7140 — 高速/中速馈纸扫描仪（ADF）官方驱动清单

> 品牌：Fujitsu｜型号：fi-7140｜整理：2026-12-26｜只收官方链接，不转载驱动文件。下载前核对机身铭牌全名（含 II / W / C / CW 等后缀），后缀不同驱动/固件可能不通用。

## 类型与速度
- A4 馈纸双面，40ppm/80ipm（200dpi级，fi-71xx 入门款）
- 馈纸式（ADF）双面扫描为主；速度为厂商口径（多为 A4/Letter、200–300dpi），实际受分辨率、彩色模式、PC 与接口影响。

## 耗材
- 搓纸轮/分离轮套件（Pick/Brake Roller），定期清洁玻璃与滚轮
- 常见故障先查：搓纸轮打滑（不进纸）、分离轮老化（双张）、玻璃/滚轮脏（竖线、歪斜）。更换后在驱动/维护工具里清零计数（如有）。

## 官方驱动 / 支持页
- 官方支持页（fi-7140/7160/7180/7240/7260/7280 Win11 兼容 FAQ）：https://fi-faq.pfu.ricoh.com/hc/en-us/articles/14232233199897-fi-7140-fi-7160-fi-7180-fi-7240-fi-7260-fi-7280 ；同系下载页：https://www.pfu.ricoh.com/global/scanners/fi/dl/win-11-fi-7x60.html
- 安装顺序：先装官方驱动/全套包，再连接 USB/网络；旧驱动先卸载并重启。不要用第三方驱动站的打包包。

## Windows 11 注意点
- Win11 支持（PaperStream IP 3.0.2+，FAQ 已核实）；Windows on Arm 不支持。先装驱动再插 USB。
- 通用：Win11 64 位优先；Arm 版 Windows 多数扫描驱动不支持；第三方采集软件需确认 TWAIN/ISIS 位数（32/64）与驱动一致。

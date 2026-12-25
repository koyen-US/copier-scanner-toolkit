# Fujitsu fi-6240 — 高速/中速馈纸扫描仪（ADF）官方驱动清单

> 品牌：Fujitsu｜型号：fi-6240｜整理：2026-12-26｜只收官方链接，不转载驱动文件。下载前核对机身铭牌全名（含 II / W / C / CW 等后缀），后缀不同驱动/固件可能不通用。

## 类型与速度
- A4 馈纸双面+平板，60ppm/120ipm（fi-6140/6240 系）
- 馈纸式（ADF）双面扫描为主；速度为厂商口径（多为 A4/Letter、200–300dpi），实际受分辨率、彩色模式、PC 与接口影响。

## 耗材
- 搓纸轮/分离轮套件
- 常见故障先查：搓纸轮打滑（不进纸）、分离轮老化（双张）、玻璃/滚轮脏（竖线、歪斜）。更换后在驱动/维护工具里清零计数（如有）。

## 官方驱动 / 支持页
- 官方支持页（PaperStream IP ISIS for fi-6x40/6x30，含 fi-6240）：https://www.pfu.ricoh.com/global/scanners/fi/support/software/fi6x30-fi6x40-ps-ip-isis.html ；TWAIN 页：https://www.pfu.ricoh.com/global/scanners/fi/support/software/v9211307.html
- 安装顺序：先装官方驱动/全套包，再连接 USB/网络；旧驱动先卸载并重启。不要用第三方驱动站的打包包。

## Windows 11 注意点
- 官方未承诺 Win11（驱动年代久）；试装前备份，失败回 Win10。注意 fi-6240 与 fi-6240Z 驱动勿混。
- 通用：Win11 64 位优先；Arm 版 Windows 多数扫描驱动不支持；第三方采集软件需确认 TWAIN/ISIS 位数（32/64）与驱动一致。

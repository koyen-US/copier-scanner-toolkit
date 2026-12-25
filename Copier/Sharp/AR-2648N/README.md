# 夏普 Sharp AR-2648N

> 复印机/数码复合机官方驱动清单（2000-2020 热门型号，中国区优先）。只收官方链接，不收第三方下载站；未核实到官方文件直链时给官方支持/下载页并注明，不编造 URL。核实日期：2026-12-26（browser.search）。

## 类型

A3 黑白数码复合机（26 页/分级，N 版带网络打印）

## 耗材

MX-237CT / MX-238CT 黑色墨粉（同 2048/2348 平台，下单前核对粉盒标签）；鼓组件/载体以官方耗材表为准

> 耗材编号存在地区差异，下单前以机身内现有粉盒标签和官方耗材页为准；鼓/载体/废粉盒寿命与更换需按机器计数器和维修手册，不要只换粉不保养。

## 官方驱动下载

- [夏普全球官方驱动检索（global.sharp）](https://global.sharp/restricted/products/copier/downloads/select_us_driver.html?region=1) — 官方支持页，非直链：搜 AR-2648N

- 下载要点：核对机身铭牌完整型号（含后缀如 S/D/N、AM/AF、ci、NDA），选 Windows 64 位、简体中文（如有）；日常打印选 PCL6/KX，PS/KPDL 仅在机器装有 PS 选件且有排版需求时装。
- 打印驱动与扫描驱动（TWAIN/WIA）常分开，装完打印不等于能扫描。

## Windows 11 注意点

Win11 无专版时用 Win10 64 位 PCL6；网络机固定 IP 后用 Standard TCP/IP Port，勿用 WSD 端口（易脱机）。扫描到文件夹注意 Win11 已默认禁用 SMB1，老固件 SMB 扫描可能失败，改扫描到邮箱/USB 或升级固件（经销商）。

- 通用：先卸载旧驱动并重启 Print Spooler；网络机固定 IP、用 Standard TCP/IP Port，避免 WSD 端口脱机；共享打印报错 0x0000011b 时优先改每台电脑直连 IP 安装。不要关闭驱动签名校验去装第三方改包。

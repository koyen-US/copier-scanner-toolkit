# 富士施乐 DocuCentre S2011

> 复印机/数码复合机官方驱动清单（2000-2020 热门型号，中国区优先）。只收官方链接，不收第三方下载站；未核实到官方文件直链时给官方支持/下载页并注明，不编造 URL。核实日期：2026-12-26（browser.search）。

## 类型

A3 黑白数码复合机（20 页/分级，S2011N/NDA 同族）

## 耗材

CT202384 大容量 / CT202385 标准容量黑色墨粉；CT351007 感光鼓（官方中国耗材页核实）

> 耗材编号存在地区差异，下单前以机身内现有粉盒标签和官方耗材页为准；鼓/载体/废粉盒寿命与更换需按机器计数器和维修手册，不要只换粉不保养。

## 官方驱动下载

- [富士胶片商业创新中国官方耗材页](https://www.fujifilm-fb.com.cn/fbcn/zh-cn/products/supplies-and-more/consumable) — 官方页核实耗材编号
- [富士胶片官方驱动支持（support-fb.fujifilm.com）](https://support-fb.fujifilm.com/processDriverForm.do?ctry_code=SG&lang_code=zh_CN&d_lang=zh_CN&corp_pid=DCS2110&rts=null&model=DocuCentre+S2110&type_id=2&oslist=Windows+8.1&lang_list=zh_CN) — 注意：此为同族 S2110 官方页入口示例，下载时必须在站内改选 DocuCentre S2011 型号，勿直接装 S2110 包；本次未核实到 S2011 专属 URL，故不编造

- 下载要点：核对机身铭牌完整型号（含后缀如 S/D/N、AM/AF、ci、NDA），选 Windows 64 位、简体中文（如有）；日常打印选 PCL6/KX，PS/KPDL 仅在机器装有 PS 选件且有排版需求时装。
- 打印驱动与扫描驱动（TWAIN/WIA）常分开，装完打印不等于能扫描。

## Windows 11 注意点

Win11 用 Win10 64 位包试装/INF 手动添加；N 版网络机固定 IP。双面/输稿器为选配，驱动选项与实机配置须一致。

- 通用：先卸载旧驱动并重启 Print Spooler；网络机固定 IP、用 Standard TCP/IP Port，避免 WSD 端口脱机；共享打印报错 0x0000011b 时优先改每台电脑直连 IP 安装。不要关闭驱动签名校验去装第三方改包。

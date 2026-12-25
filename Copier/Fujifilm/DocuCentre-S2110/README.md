# 富士施乐/富士胶片 DocuCentre S2110

> 复印机/数码复合机官方驱动清单（2000-2020 热门型号，中国区优先）。只收官方链接，不收第三方下载站；未核实到官方文件直链时给官方支持/下载页并注明，不编造 URL。核实日期：2026-12-26（browser.search）。

## 类型

A3 黑白数码复合机（21 页/分级，S2110NDA 同族）

## 耗材

黑色墨粉盒（与 S2011 族相近，下单前核对标签；官方中国耗材页可查编号）；感光鼓 CT351007 族

> 耗材编号存在地区差异，下单前以机身内现有粉盒标签和官方耗材页为准；鼓/载体/废粉盒寿命与更换需按机器计数器和维修手册，不要只换粉不保养。

## 官方驱动下载

- [富士胶片官方驱动页 DocuCentre S2110（support-fb.fujifilm.com，简体中文）](https://support-fb.fujifilm.com/processDriverForm.do?ctry_code=SG&lang_code=zh_CN&d_lang=zh_CN&corp_pid=DCS2110&rts=null&model=DocuCentre+S2110&type_id=2&oslist=Windows+8.1&lang_list=zh_CN) — 官方型号支持页，非文件直链：页内选操作系统后下载；本次核实到打印驱动 v6.7.3.1、扫描驱动 v2.0.1.0 条目
- [富士胶片商业创新中国官方耗材页](https://www.fujifilm-fb.com.cn/fbcn/zh-cn/products/supplies-and-more/consumable) — 查耗材编号

- 下载要点：核对机身铭牌完整型号（含后缀如 S/D/N、AM/AF、ci、NDA），选 Windows 64 位、简体中文（如有）；日常打印选 PCL6/KX，PS/KPDL 仅在机器装有 PS 选件且有排版需求时装。
- 打印驱动与扫描驱动（TWAIN/WIA）常分开，装完打印不等于能扫描。

## Windows 11 注意点

驱动年代较早，Win11 多需用 Win10/8.1 64 位包试装或 INF 手动添加；32 位包不能装 64 位系统。扫描驱动单独装，TWAIN 应用需 32/64 位对应。

- 通用：先卸载旧驱动并重启 Print Spooler；网络机固定 IP、用 Standard TCP/IP Port，避免 WSD 端口脱机；共享打印报错 0x0000011b 时优先改每台电脑直连 IP 安装。不要关闭驱动签名校验去装第三方改包。

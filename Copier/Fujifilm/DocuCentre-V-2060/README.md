# 富士施乐 DocuCentre-V 2060

> 复印机/数码复合机官方驱动清单（2000-2020 热门型号，中国区优先）。只收官方链接，不收第三方下载站；未核实到官方文件直链时给官方支持/下载页并注明，不编造 URL。核实日期：2026-12-26（browser.search）。

## 类型

A3 黑白数码复合机（20 页/分级，DocuCentre-V 平台）

## 耗材

黑色墨粉盒+感光鼓（编号查官方中国耗材页）

> 耗材编号存在地区差异，下单前以机身内现有粉盒标签和官方耗材页为准；鼓/载体/废粉盒寿命与更换需按机器计数器和维修手册，不要只换粉不保养。

## 官方驱动下载

- [富士胶片官方驱动页 DocuCentre-V 2060（support-fb.fujifilm.com）](https://support-fb.fujifilm.com/processDriverForm.do?ctry_code=SG&lang_code=zh_TW&d_lang=zh_TW&corp_pid=DCV2060&rts=null&model=DocuCentre-V+2060&type_id=5&lang_list=zh_TW) — 官方型号支持页，非直链：选 OS=Windows 11/10 64 位、语言简体中文（如有）后下载 PCL 驱动

- 下载要点：核对机身铭牌完整型号（含后缀如 S/D/N、AM/AF、ci、NDA），选 Windows 64 位、简体中文（如有）；日常打印选 PCL6/KX，PS/KPDL 仅在机器装有 PS 选件且有排版需求时装。
- 打印驱动与扫描驱动（TWAIN/WIA）常分开，装完打印不等于能扫描。

## Windows 11 注意点

V 平台驱动维护较久，Win11 优先选页面最新 PCL 64 位；账号/部门管理开启时驱动需填用户 ID。扫描到 SMB 注意 Win11 凭据与 SMB 版本。

- 通用：先卸载旧驱动并重启 Print Spooler；网络机固定 IP、用 Standard TCP/IP Port，避免 WSD 端口脱机；共享打印报错 0x0000011b 时优先改每台电脑直连 IP 安装。不要关闭驱动签名校验去装第三方改包。

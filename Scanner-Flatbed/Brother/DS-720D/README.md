# Brother DS-720D 官方驱动

- 品牌：Brother
- 类型：便携馈纸式（非平板，双面，USB 供电）
- 光学分辨率：600×600 dpi（插值 1200 dpi）
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Brother 官方 FAQ（繁体中文）：DS-720D 完整驱动包安装](https://support.brother.com/g/b/sp/faqend.aspx?c=tw&lang=zh&prod=ds720d_all&faqid=faq00100484_000)
  - 链接性质：官方支持页
- [Brother 官方规格页：DS-720D](https://support.brother.com/g/b/spec.aspx?c=sg&lang=en&prod=ds720d_all)
  - 链接性质：官方规格页

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

与 DS-620 同代，官方 OS 支持以 Win10 为上限口径，Win11 未明确标注；用完整驱动包尝试安装，双面扫描在第三方 TWAIN 软件里需手动选双面源。

## 备注

D=双面；与 DS-620 驱动包相近但下载时仍按型号选。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

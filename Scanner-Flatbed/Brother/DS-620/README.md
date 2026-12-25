# Brother DS-620 官方驱动

- 品牌：Brother
- 类型：便携馈纸式（非平板，单面，USB 供电）
- 光学分辨率：600×600 dpi（插值 1200 dpi）
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Brother 官方 Supported OS 页：DS-620](https://support.brother.com/g/b/sp/oslist.aspx?c=eu_ot&lang=en&prod=ds620_all)
  - 链接性质：官方支持页
- [Brother 官方规格页：DS-620](https://support.brother.com/g/b/spec.aspx?c=us&lang=en&prod=ds620_all)
  - 链接性质：官方规格页

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

官方 Supported OS 列表最高到 Windows 10，未列 Windows 11。Win11 上装 Win10 版完整驱动包属尝试，DSmobileCapture/按键可能异常；先断开 USB 装驱动，提示时再插。

## 备注

Brother 无主流独立平板扫描仪，本品牌收录的是便携/馈纸型号，类型已标注，勿当平板用（不能扫书本/厚物）。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

# Brother ADS-1600W 官方驱动

- 品牌：Brother
- 类型：桌面馈纸式 ADF（非平板，双面，Wi-Fi）
- 光学分辨率：600×600 dpi（插值 1200×1200 dpi）
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Brother 官方规格页：ADS-1600W](https://support.brother.com/g/b/spec.aspx?c=hk&lang=en&prod=ads1600w_eu_as_cn)
  - 链接性质：官方规格页（prod 代码含 cn，中国区同硬件口径）

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

已停产型号，驱动包年代较早；Win11 先在 support.brother.com 该型号 Downloads 核对 OS 选项，无 Win11 时用 Win10 版尝试，网络扫描需重配 IP/防火墙放行。

## 备注

20 页 ADF；不能扫装订书本，厚卡走直通通道（以手册为准）。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

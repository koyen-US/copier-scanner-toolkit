# Brother ADS-2100 官方驱动

- 品牌：Brother
- 类型：桌面馈纸式 ADF（非平板，双面）
- 光学分辨率：600×600 dpi 级（文档扫描仪口径，下载前以官方规格页复核）
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Brother 官方下载页：ADS-2100](https://support.brother.com/g/b/downloadlist.aspx?c=my&lang=en&prod=ads2100_eu_as_cn&os=115)
  - 链接性质：官方下载列表页（内含 Full Driver & Software Package / Scanner Driver）
- [Brother 官方产品支持首页：ADS-2100](https://support.brother.com/g/b/producttop.aspx?c=eu_ot&lang=en&prod=ads2100_eu_as_cn)
  - 链接性质：官方支持页（含 Supported OS 入口）

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

官方下载页完整包版本较老（2014 年 H1）；Win11 优先只装 Scanner Driver for Local Connection 验证 TWAIN/WIA，再决定是否装老完整包，避免附赠软件报错。

## 备注

注意与 ADS-2100e 区分，驱动包不同。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

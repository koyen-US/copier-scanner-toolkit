# Epson Perfection V850 Pro 官方驱动

- 品牌：Epson
- 类型：A4 旗舰平板式影像/胶片扫描仪（双镜头 CCD）
- 光学分辨率：反射稿 4800 dpi / 胶片架 6400 dpi（副扫描 9600 dpi 微步进）
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [爱普生中国支持页：Perfection V850 Pro](https://www.epson.com.cn/services/supportproduct.html?p=15dd9675bd5e40e5aea0e2ac08e555d7&tab=1)
  - 链接性质：官方支持页（内含 web 驱动安装程序（推荐）与扫描驱动）
- [爱普生中国官方规格彩页 PDF](https://eposs.epson.com.cn/EPSON/assets/resource/Download/Product/3e/3ec31262-c294-4d56-94aa-4a692ec51383/V850P-ESS200309AZ.pdf)
  - 链接性质：官方规格 PDF 直链

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

优先用支持页的 Windows web 驱动安装程序（推荐）；Win11 装后用 EPSON Scan 2/对应版本验证胶片模式与 SilverFast 授权，别用系统通用驱动替代。

## 备注

光学密度 4.0 Dmax；分辨率分反射/胶片两种口径，勿只写 6400。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

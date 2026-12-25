# Canon CanoScan LiDE 300 官方驱动

- 品牌：Canon
- 类型：A4 平板式（CIS，USB 供电）
- 光学分辨率：2400×2400 dpi
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [佳能中国产品规格页：LiDE 300](https://m.canon.com.cn/product/lide300/standard.html)
  - 链接性质：官方规格页
- [佳能中国下载与支持入口（改选 LiDE 300）](https://www.canon.com.cn/supports/download/sims/list/slist?fileTypeId=23&categoryId=14&seriesId=64&modelId=953&OSName=Windows%2010%20(x64)&channel=1)
  - 链接性质：官方支持入口（预选 220，需改选）

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

官方产品页 OS 列表含 Windows 11；驱动为 ScanGear + IJ Scan Utility（Ver.1.01，2021-10 更新）。USB Mini-B 供电，接口供电不足时会断连，换直连主板口。

## 备注

注意分辨率低于 220/400，不要按 4800 dpi 预期。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

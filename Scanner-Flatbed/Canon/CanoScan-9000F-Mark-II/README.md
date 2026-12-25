# Canon CanoScan 9000F Mark II 官方驱动

- 品牌：Canon
- 类型：A4 平板式胶片扫描仪（CCD，带胶片适配器）
- 光学分辨率：胶片 9600×9600 dpi / 照片文档 4800×4800 dpi
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Canon 官方驱动详情页：9000F MarkII Scanner Driver Ver.1.02 (Windows)](https://id.canon/en/support/0101095301?model=6218B)
  - 链接性质：官方驱动详情页（页内下载）
- [Canon 官方规格页（欧洲）](https://www.canon-europe.com/business/products/scanners/flatbed-scanners/canoscan_9000f_markii/specifications/)
  - 链接性质：官方规格页

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

Ver.1.02 明确新增 Windows 11 支持；含 ScanGear + IJ Scan Utility。系统升级后 SCAN 按键失效时按官方说明重装驱动。高分辨率扫描幅面受限（A4 最高约 3800 dpi，官方规格注）。

## 备注

中国区下载时在 canon.com.cn 选 CanoScan 系列对应型号，海外页作版本核对。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

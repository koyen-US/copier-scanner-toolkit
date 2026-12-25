# Canon CanoScan 9000F 官方驱动

- 品牌：Canon
- 类型：A4 平板式胶片扫描仪（CCD，带胶片适配器）
- 光学分辨率：胶片 9600×9600 dpi / 反射稿 4800×4800 dpi
- 收录范围：2000–2020 年热门型号；只收官方链接，不收第三方驱动站，不提供驱动文件本体。

## 官方链接

- [Canon 官方规格页（欧洲）](https://www.canon-europe.com/business/products/scanners/flatbed-scanners/canoscan_9000f/specifications/)
  - 链接性质：官方规格页
- [佳能中国下载与支持入口（改选 CanoScan 系列 > 9000F）](https://www.canon.com.cn/supports/download/sims/list/slist?fileTypeId=23&categoryId=14&seriesId=64&modelId=953&OSName=Windows%2010%20(x64)&channel=1)
  - 链接性质：官方支持入口（需改选系列与型号）

> 说明：上表没有 .exe/.zip 文件直链的，均为官方支持/下载列表/驱动详情页，进页后按操作系统选对应条目下载。不要从第三方站补所谓直链。

## Windows 11 注意点

未核实到 9000F（非 Mark II）的官方 Win11 驱动标注；勿直接套 Mark II 驱动。Win11 上先查中国区该型号驱动列表，无 Win11 条目时属尝试性安装，胶片模式最易出问题。

## 备注

与 Mark II 外观/规格接近但驱动分开，认准机身铭牌。

## 安装通用顺序

1. 先断开扫描仪 USB（网络型先确认 IP），以管理员身份装官方驱动包。
2. 安装程序提示连接时再插 USB / 搜索网络设备。
3. 装完用官方扫描软件（EPSON Scan / IJ Scan Utility / Brother 工具）各扫一页彩色 A4 验证，再接第三方 TWAIN/WIA 软件。
4. 升级 Windows 后按键扫描失效的，优先重装同版本官方驱动，不要先装系统通用驱动覆盖。

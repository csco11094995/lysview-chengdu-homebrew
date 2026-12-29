# Lysview v2.1.0 成都油价 + 简体中文界面自用包说明

生成时间：2026-12-30

## 1. 当前版本

当前推荐版本为 **`2.1.0-cd3`**：

- 应用版本：`2.1.0-cd3`
- `ApplicationVersion`：`17`
- 包 ID：`0x000000B9`
- 适用 IHU：`3.2`
- 应用显示名：中文系统下为 **“Lysview 中文自用版”**；Homebrew 索引名仍保留 `Lysview`，避免同 ID/同名源识别混乱。
- 未修改 `Auto.exe`，内嵌 Android Auto+ 仍为 **3.1.0**，不是官方独立的 3.6.0。

`cd3` 在 `cd2` 的成都油价页基础上，增加了简体中文界面和内置中文字体。

## 2. 本次完成的功能

### 2.1 成都油价页

1. 原英国油站列表替换为成都油价卡片：92#、95#、98#、0# 柴油。
2. 在线读取 `https://www.qiyoujiage.cn/sichuan/chengdu/`，失败时自动尝试 `http://`。
3. 内置 2026-12-25 页面价格作为离线兜底：
   - 92#：7.89 元/升
   - 95#：8.43 元/升
   - 98#：9.63 元/升
   - 0# 柴油：7.50 元/升
   - 页面显示下轮调价时间：2027-01-04。
4. 已把 `Lysview.exe` 中原第 3 个站点 `storelocator.asda.com` 等长替换为 `www.qiyoujiage.cn`，用于通过车机原生网络框架的域名注册限制。
5. 已停用旧英国油价任务，避免继续请求英国油站接口；天气模块使用的第 1、2 个站点未改。

价格口径：四川发改委公布的是**最高零售价格**，加油站可在不超过最高零售价的范围内自主优惠；本页面不是每个加油站的实时挂牌价或优惠价。

油价数据以后主要靠车机联网自动刷新，不需要每次插 U 盘更新价格。只有修改界面、解析规则或程序文件时，才需要重新安装整个应用包。

### 2.2 简体中文界面

已翻译主要可见界面，包括：

- 主页、设置页、底部标签和首页快捷应用；
- 成都油价页、天气页、城市选择页；
- CarPlay / Android Auto 状态与提示；
- 车门、车窗、轮胎、续航、油耗等车辆状态；
- 浏览器基础提示、键盘按钮、主题颜色和设置项；
- 日期改为“2026年12月30日 周三”这类中文格式；
- 天气风速单位改为 `km/h`，天气描述改为中文。

保留英文的内容主要是品牌名和技术标识：`CarPlay`、`Android Auto`、`iPhone`、`Lysview`、`Open-Meteo.com`、URL、单位符号以及部分车机/系统原生弹窗。

### 2.3 内置中文字体

已把开源文泉驿微米黑字体打包进 QML：

```text
qml/fonts/WQYMicroHei.ttf
大小：4,626,376 字节
内部字体家族名：WenQuanYi Micro Hei
```

同时保留字体许可证文件：

```text
qml/fonts/LICENSE_Apache2.txt
qml/fonts/LICENSE_GPLv3.txt
qml/fonts/README.txt
```

实现方式：

1. `Theme.qml` 提供统一的 `fontFamily`；
2. `main.qml` 通过 `FontLoader` 加载 `WQYMicroHei.ttf`；
3. 字体加载完成后把家族名应用到全部 69 个 `Text` 元素；
4. 已检查 QML 中出现的全部非 ASCII 字符，字体缺字数量为 **0**。

选择完整字体而不是子集字体，是为了支持城市搜索返回的任意中文地名。代价是安装包增大约 4.4 MB。

### 2.4 城市选择的中文可用性

车机内自带的 Lysview 键盘仍是 QWERTY 英文键盘，**没有内置中文输入法**。因此城市搜索建议：

- 直接输入拼音，例如 `chengdu`、`beijing`、`shanghai`；
- 或输入英文城市名；
- 搜索接口已改为 `language=zh`，返回结果会显示中文城市名。

另外做了两个成都本地化便利处理：

1. 未保存城市时，天气页默认使用成都坐标 `30.66667, 104.06667`；
2. 城市选择页增加“直接选择成都”按钮，可跳过键盘输入。

## 3. 电脑端校验结果

已完成以下电脑端检查：

- 全部 QML 文件通过 `qmllint 6.12.1` 语法检查，无 `[syntax]` 错误；
- 使用 PySide6 离屏 QML 引擎实际加载 `main.qml`，组件状态为 `Ready`，无 QML 组件错误；
- Qt 字体数据库可成功加载 `WQYMicroHei.ttf`，家族名为 `WenQuanYi Micro Hei`；
- QML 非 ASCII 字符字体覆盖检查：缺字 0 个；
- 重新请求成都油价网页成功，Node 执行包内解析函数得到 92# 7.89、95# 8.43、98# 9.63、0# 7.50；
- `repo-tool.py check` 对 Homebrew 自定义源输出 `all good`；
- ZIP 完整性测试通过，索引中的大小和 SHA256 与包文件一致；
- ZIP 内没有 `._*` AppleDouble 文件或 `.DS_Store`；
- DG VBF 解包验证通过，包含字体、`ApplicationVersion=17` 和 `v2.1.0-cd3`；
- VBF 打包脚本输出 `checksums, offsets and sizes all agree`。

这些检查只证明包结构、语法、字体覆盖、哈希、解析逻辑和打包结果正确。**尚未进行实车测试**。车机旧版 Qt/Windows CE 对 TTF 异步加载、中文渲染、触摸布局、网络授权、TLS 和重启稳定性仍需在停车状态下验证。

## 4. 文件清单与校验值

### 4.1 Homebrew 包

```text
0x000000B9-2.1.0-cd3.zip
大小：4,195,567 字节
SHA256：4246bc102ce54aff06d95b98466af11fc314785aeb9cc607b2a603fc8134175b
```

### 4.2 Homebrew 自定义源目录

```text
lysview-chengdu-homebrew/
├── spappstore.json
├── README.md
├── INSTALL.zh-CN.md
├── images/0x000000B9.png
└── packages/0x000000B9-2.1.0-cd3.zip
```

源索引版本：`2.1.0-cd3`，`versionCode=17`，`discoverable=false`。

### 4.3 U 盘备用 VBF

```text
Lysview_v2.1.0-cd3-DG.vbf
大小：5,495,254 字节
SHA256：c8581a4c128f2c23663417fa54de13b1a0e8db707bfb257153dd6982c3e4fd89

Lysview_v2.1.0-cd3-ZZ.vbf
大小：5,495,254 字节
SHA256：e546536416b0a2029d7e977517899ee78838aeb7ece5b217f0f9b71a88c74a53
```

两个 VBF 内容相同，只有 VBF 部署版本字母不同：

- `DG`：适用于车上 `31667039` 部件最高版本为 `DF`、且没有装过更高版本的情况。
- `ZZ`：最高版本号，适合不确定车上是否有 `FA` 或更高版本时使用；缺点是以后普通字母版本的 USB VBF 可能被判定为更低版本。

## 5. 方式一：Homebrew 自定义源安装（推荐先试）

Homebrew 不能从 Mac 的本地文件夹直接安装；自定义源必须放在车机可访问的 **HTTPS** 地址上。普通 `http://` 地址会被 Homebrew 拒绝。

### 5.1 发布源

1. 把 `lysview-chengdu-homebrew` 文件夹**里面的全部内容**上传到 GitHub 公开仓库、GitHub Pages、Cloudflare Pages 或其他 HTTPS 静态托管。
2. 确保仓库/目录根层直接能看到：

```text
spappstore.json
packages/
images/
README.md
```

不要在外层再套一层 `lysview-chengdu-homebrew` 文件夹，否则车机会找不到 `spappstore.json`。

### 5.2 车机添加源

1. 车机打开 **Homebrew**。
2. 进入 **Repositories**。
3. 点 **Add repository**。
4. 输入 `用户名/仓库名`，或完整 HTTPS 文件夹地址。
5. 添加后进入 **Apps**，找到 **Lysview**，点 **Install**。
6. 安装完成后重启车机，或按车机提示重新进入应用列表。

国内网络访问 GitHub 可能不稳定；如果 GitHub 打不开，可把同一目录放到可访问的 HTTPS 静态托管上。

### 5.3 与官方源共存

自定义包和官方 `Zephyre195/lysviewv2.0` 都使用：

- PackageID：`0x000000B9`
- 应用名：`Lysview`

如果车机已经从官方源安装 Lysview，Homebrew 可能不会直接把另一个源的高版本当作更新。处理顺序：

1. 优先在 Homebrew 的 **Installed** 中找到 Lysview，查看是否有“切换仓库/Repository”入口；
2. 如果没有切换入口，先从 Homebrew 卸载官方 Lysview，再添加自定义源安装；
3. 如果之前用 U 盘安装过 Lysview，Homebrew 可能不会接管，需要先删除旧 Lysview，或用本次 VBF 覆盖安装。

不要同时安装 QwenPlay，它与 Lysview 共用 `0x000000B9`。

## 6. 方式二：U 盘 VBF 备用安装

本次检查时没有检测到名为 `USB` 的 U 盘，因此没有写入、格式化或删除任何 U 盘文件。

需要操作时，必须先由你确认：

1. U 盘备份好数据，格式化为 **FAT32**。
2. 只复制一个 VBF 到 U 盘根目录：
   - 已知车上 Homebrew/Gracenote 部件为 `31667039/DF`，且没装过更高版本：用 `Lysview_v2.1.0-cd3-DG.vbf`；
   - 不确定或可能装过更高版本：用 `Lysview_v2.1.0-cd3-ZZ.vbf`。
3. 不要同时放 `DG` 和 `ZZ` 两个同部件号 VBF。
4. 安全推出 U 盘，插入车机 USB 口。
5. 车辆解锁并通电，按车机提示安装；安装过程中不要拔 U 盘或断电。
6. 安装完成后重启车机。

注意：VBF 仍使用部件号 `31667039`，而该部件号与 Gracenote 数据库相关。安装后重启可能再次出现“Gracenote 更新错误/请联系沃尔沃厂家更新”的提示；若关闭后 Homebrew 和 Lysview 可正常使用，可先观察音乐元数据。若弹窗反复出现或影响音乐信息，需要用官方 Gracenote 修复盘、VIDA 或沃尔沃专修/4S 处理。

## 7. 关于 Android Auto+ 3.6.0

本次没有完成 Lysview 内嵌 Android Auto+ 3.6.0 升级。

Lysview 里的 `Auto.exe` 是 aaayd Android Auto+ 3.1.0 的深度改造分支，通过共享内存 `LysviewAuto`、事件 `LysviewAutoNews`、`LysviewAutoWork` 与 `Lysview.exe` 交换画面、触摸、状态和日志。官方 Android Auto+ 3.6.0 是独立程序 `AAProdigy.exe`，PackageID `0x000000DA`，没有 Lysview 的共享内存适配层。

直接用 3.6.0 的 `AAProdigy.exe` 覆盖 `Auto.exe` 大概率无法通信，甚至导致 Lysview 启动失败、黑屏或无声音。真正升级需要移植 `host.c/link.h` 适配层，并用 Windows CE ARM/Zig 工具链编译和实车调试。

如果只需要独立使用官方 Android Auto+ 3.6.0，可在 Homebrew 添加官方源 `aaayd/SPAppstore-Repo` 后安装；但它不能与 Lysview、CarPlay Full、Phone View 等同时运行。

## 8. 实车测试清单

1. 停车、拉手刹后操作，不要在行驶中测试。
2. 在 Homebrew 信息页确认 IHU 为 `3.2`。
3. 车机连接可访问互联网的手机热点。
4. 打开 Lysview，确认中文没有方框、按钮没有明显截断。
5. 进入“成都油价”，等待约 2–4 秒；若显示“在线更新成功”，说明网络授权、TLS/HTTP 和解析正常。
6. 进入天气页，确认默认成都天气或可通过拼音搜索城市。
7. 测试设置页、车辆页、浏览器、键盘、返回键和主页键。
8. 分别测试 CarPlay / Android Auto 的连接、声音、触摸和退出。
9. 重启车机，确认应用仍可打开、油价和城市设置仍保留。
10. 若中文仍为方框，优先检查车机是否从旧 ZIP/VBF 启动、字体文件是否在 `qml/fonts/` 下，以及 Homebrew 是否实际安装了 `2.1.0-cd3`。

## 9. 参考来源

- Lysview 仓库：<https://github.com/Zephyre195/lysviewv2.0>
- Homebrew/SPAppstore 自定义源说明：<https://github.com/aaayd/SPAppstore/blob/main/docs/repositories.md>
- 官方 Android Auto+ 仓库：<https://github.com/aaayd/SPAppstore-Repo>
- Android Auto+ 源码：<https://github.com/aaayd/SensusAndroidAutoPlus>
- 成都油价页：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 四川省发改委成品油价格通知：<https://fgw.sc.gov.cn/sfgw/tzgg/2026/12/24/23d75da8fdd2421eb1fa1cd4fa31ad2b.shtml>
- 文泉驿微米黑字体来源：<https://github.com/anthonyfok/fonts-wqy-microhei>

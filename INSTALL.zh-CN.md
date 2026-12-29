# Lysview v2.1.0 成都油价测试包改造说明

生成时间：2026-12-30

## 1. 本次已完成的内容

基于 Zephyre195 的 Lysview v2.1.0 Homebrew 包改造，版本号改为：

- 应用版本：`2.1.0-cd2`
- `ApplicationVersion`：`16`
- 包 ID：`0x000000B9`
- 适用 IHU：`3.2`
- 未修改 `Auto.exe`，因此内嵌 Android Auto+ 仍为 **3.1.0**，不是 3.6.0。

油价页改动：

1. 原英国油站列表替换为成都油价卡片：92#、95#、98#、0# 柴油。
2. 在线读取 `https://www.qiyoujiage.cn/sichuan/chengdu/`，失败时自动尝试 `http://`。
3. 内置 2026-12-25 页面价格作为离线兜底：
   - 92#：7.89 元/升
   - 95#：8.43 元/升
   - 98#：9.63 元/升
   - 0# 柴油：7.50 元/升
   - 页面显示下轮调价时间：2027-01-04。
4. 为绕过车机原生网络框架的域名注册限制，已把 `Lysview.exe` 中原第 3 个站点 `storelocator.asda.com` 等长替换为 `www.qiyoujiage.cn`。这是二进制字符串补丁，没有重新编译整个程序。
5. 已停用旧英国油价任务，避免它继续请求英国油站接口；天气模块使用的第 1、2 个站点未改。

价格口径：四川发改委公布的是**最高零售价格**，加油站可在不超过最高零售价的范围内自主优惠；本页面不是每个加油站的实时挂牌价或优惠价。

## 2. 已做的电脑端校验

- Homebrew 自定义源工具 `repo-tool.py check`：`all good`。
- Homebrew ZIP 内 `ManifestFile.ini`、`Lysview.exe`、`qml/Fuel.qml`、`store.json` 均存在。
- 用 Node 实际执行了包内 `Fuel.qml` 的价格解析函数，成功解析当前成都页的 4 个价格和日期。
- 油价网站实测：
  - HTTPS 返回 200，支持 TLS 1.2；
  - HTTP 返回 200；
  - 证书链可验证，`ca.pem` 内包含 ISRG Root X1 等根证书。
- VBF 打包脚本自检通过。

这些校验只证明包结构、哈希、解析逻辑和打包结果正确，**没有进行实车测试**。车机旧版 Qt/Windows CE 的 TLS、中文显示、触摸布局、网络授权和重启行为仍需实车验证。

## 3. 文件清单

### Homebrew 自定义源

目录：

```text
lysview-chengdu-homebrew/
├── spappstore.json
├── images/0x000000B9.png
└── packages/0x000000B9-2.1.0-cd2.zip
```

Homebrew 包：

```text
0x000000B9-2.1.0-cd2.zip
大小：2,039,372 字节
SHA256：34f5217562d99e179774d05ac1e6df982995461be7b4ce03c71029e41c5b2ac3
```

### U 盘备用 VBF

```text
dist/Lysview_v2.1.0-cd2-DG.vbf
SHA256：9c21b6a4ce899c2016ef9814936e1dfab5dbfd62350c026713d6c0403131d0b2

dist/Lysview_v2.1.0-cd2-ZZ.vbf
SHA256：3e890202fcac5075a725ea871e67ff461476164b9010b4a0183ecf9cf37bc114
```

两个 VBF 内容相同，只有 VBF 部署版本字母不同：

- `DG`：适用于车上 `31667039` 部件最高版本为 `DF`、且没有装过更高版本的情况。
- `ZZ`：最高版本号，适合不确定车上是否有 `FA` 或更高版本时使用；缺点是以后普通字母版本的 USB VBF 可能被判定为更低版本。

## 4. 方式一：用 Homebrew 自定义源安装（推荐先试）

Homebrew 不能从 Mac 的本地文件夹直接安装；自定义源必须放在车机可访问的 **HTTPS** 地址上。普通 `http://` 地址会被 Homebrew 拒绝。

### 4.1 发布到 GitHub

1. 在 GitHub 新建一个**公开仓库**，例如 `lysview-chengdu`。
2. 把本机 `lysview-chengdu-homebrew` 文件夹**里面的全部内容**上传到仓库根目录，确保仓库根目录能直接看到：

```text
spappstore.json
packages/
images/
README.md
```

不要把外层 `lysview-chengdu-homebrew` 文件夹再套一层，否则车机会找不到 `spappstore.json`。

3. 等待 GitHub 页面文件可访问。

### 4.2 车机添加源

1. 车机打开 **Homebrew**。
2. 进入 **Repositories**。
3. 点 **Add repository**。
4. 输入：

```text
你的GitHub用户名/lysview-chengdu
```

例如 `phantasmal/lysview-chengdu`。

5. 添加后进入 **Apps**，找到 **Lysview**，点 **Install**。
6. 安装完成后重启车机或按车机提示重新进入应用列表。

如果车机连的是手机热点，要确认手机热点能访问 GitHub。国内网络访问 GitHub 可能不稳定；若 GitHub 打不开，可把同一个目录放到任意支持 HTTPS 和公网证书的静态网站/GitHub Pages/Cloudflare Pages 上，然后在 Homebrew 输入完整地址：

```text
https://你的域名/lysview-chengdu/
```

### 4.3 与官方源共存的注意事项

自定义包和官方 `Zephyre195/lysviewv2.0` 都使用：

- PackageID：`0x000000B9`
- 应用名：`Lysview`

如果车机已经从官方源安装了 Lysview，Homebrew 可能不会直接把另一个源的高版本当作更新。处理顺序：

1. 优先在 Homebrew 的 **Installed** 中找到 Lysview，查看是否有“切换仓库/Repository”按钮，切换到自定义源；
2. 如果没有切换入口，先从 Homebrew 卸载官方 Lysview，再添加自定义源安装；
3. 如果之前是用 U 盘安装的 Lysview，Homebrew 可能不会接管，需要先按车机应用管理方式删除旧 Lysview，或先用本次 VBF 覆盖安装。

不要同时安装 QwenPlay，它与 Lysview 共用 `0x000000B9`。

## 5. 方式二：U 盘 VBF 备用安装

当前电脑没有检测到名为 `USB` 的 U 盘，因此本次没有写入或格式化 U 盘。

需要操作时，必须先由你确认：

1. U 盘备份好数据，格式化为 **FAT32**。
2. 只复制一个 VBF 到 U 盘根目录：
   - 已知车上 Homebrew 为 `31667039/DF`，且没装过 CarPlay Full 等更高版本：用 `Lysview_v2.1.0-cd2-DG.vbf`；
   - 不确定或可能装过更高版本：用 `Lysview_v2.1.0-cd2-ZZ.vbf`。
3. 安全推出 U 盘，插入车机 USB 口。
4. 车辆解锁并通电，按车机提示安装；安装过程中不要拔 U 盘或断电。
5. 安装完成后重启车机。

U 盘里不要同时放两个同部件号 VBF，避免车机选择错误版本。

## 6. 关于 Android Auto+ 3.6.0：本次没有完成内嵌升级

Lysview 里的 `Auto.exe` 不是手机上的 Google Android Auto APK，也不是原版独立的 Android Auto+ 3.1.0 窗口程序。它是 aaayd Android Auto+ 3.1.0 的深度改造版：

- 新增 `auto/src/host.c` 和 `auto/link.h`；
- 用共享内存 `LysviewAuto` 与 `Lysview.exe` 交换画面、触摸、状态、日志；
- 声音、麦克风、驾驶屏信息由带图标的 `Lysview.exe` 代理；
- 视频帧放入共享内存，由 Lysview 显示；
- 去掉了原程序窗口、日志窗口和部分网络注册逻辑；
- 当前只支持有线连接。

官方 Android Auto+ 3.6.0 是独立的 `AAProdigy.exe`，PackageID 为 `0x000000DA`，版本号 `73`，支持有线/Wi-Fi、驾驶屏音乐/转向/地图等。它没有 Lysview 的 `host.c/link.h` 共享内存接口。

v3.1.0 到 v3.6.0 的源码差异约为 47 个文件、新增约 9800 行、删除约 2100 行，涉及会话、视频、声音、车机回调、驾驶屏、车道引导、AAC、触摸和设置。直接把 3.6.0 的 `AAProdigy.exe` 改名为 `Auto.exe` 覆盖，大概率无法通信，甚至导致 Lysview 黑屏、无声音或崩溃。

正确升级路线是：

1. 拉取 `aaayd/SensusAndroidAutoPlus` 的 v3.6.0 源码；
2. 把 Lysview 的 `host.c`、`link.h`、`car.c`、`video.c`、`settings.c` 等适配层移植到 3.6.0；
3. 合并 3.6.0 对 `session.c`、`video.c`、`sound.c`、`car.c`、`dim.c`、`plane.c` 等文件的改动；
4. 用项目自带的 Zig/Windows CE ARM 工具链重新编译 `Auto.exe`；
5. 在 IHU 3.2 实车上测试有线连接、触摸、声音、麦克风、驾驶屏和重启稳定性。

这不是改版本号或替换文件能完成的封装操作。

如果只是想单独使用官方 Android Auto+ 3.6.0，可以在 Homebrew 添加官方源 `aaayd/SPAppstore-Repo` 后安装 **Android Auto+**。但官方说明明确要求不要让它与 Lysview、CarPlay Full、Phone View 等同时运行，因为它们会占用同一套车机 CarPlay/Android Auto 资源；这会是独立 App，而不是 Lysview 内嵌升级。

## 7. 实车测试建议

1. 先停稳车辆、拉手刹，不要在行驶中操作。
2. 确认 Homebrew 信息页显示 IHU 为 `3.2`。
3. 车机连接可访问互联网的手机热点。
4. 打开 Lysview → 成都油价，等待约 2–4 秒。
5. 若显示“在线更新成功”，说明车机网络授权、TLS/HTTP 和解析均正常。
6. 若显示内置价格，记录页面状态文字；可在 Homebrew 日志中查找 `[online]`、`[unit]`、`[firewall]` 开头的日志。
7. 若中文显示为方框，说明车机 Qt 字体缺少中文字形，下一步需要把精简中文字体子集打包进 QML。
8. 若 Homebrew 提示版本不支持，先确认 IHU 版本，不要直接强制安装到 IHU 3.0。

## 8. 参考来源

- Lysview 仓库：<https://github.com/Zephyre195/lysviewv2.0>
- Homebrew/SPAppstore 自定义源说明：<https://github.com/aaayd/SPAppstore/blob/main/docs/repositories.md>
- 官方 Android Auto+ 仓库：<https://github.com/aaayd/SPAppstore-Repo>
- Android Auto+ 源码：<https://github.com/aaayd/SensusAndroidAutoPlus>
- 成都油价页：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 四川省发改委成品油价格通知：<https://fgw.sc.gov.cn/sfgw/tzgg/2026/12/24/23d75da8fdd2421eb1fa1cd4fa31ad2b.shtml>

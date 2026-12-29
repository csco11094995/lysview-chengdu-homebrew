# Lysview v2.1.0-cd4 成都油价 + 简体中文 + 国内网页入口说明

生成时间：2026-12-30

## 1. 当前版本

推荐版本：**`2.1.0-cd4`**

- 应用版本：`2.1.0-cd4`
- `ApplicationVersion` / Homebrew `versionCode`：`18`
- PackageID：`0x000000B9`
- 适用 IHU：`3.2`
- 中文系统应用名：`Lysview 中文自用版`
- 内嵌 Android Auto+：仍为 **3.1.0**，未升级到官方独立的 3.6.0。

## 2. cd4 修复和调整

### 2.1 中文排版复查

已在电脑端按 768×1024 车机分辨率离屏渲染并复查首页、油价、天气、城市、设置四个标签、车辆、游戏、Android Auto 和浏览器页。

修复内容：

1. 首页中文日期左移并允许省略，不再与左侧时钟重叠。
2. 天气每日预报重新排列日期、图标、天气、降水概率和温度，避免文字重叠。
3. 油价状态行显式左对齐、自动换行，并在字体加载完成前使用 `WenQuanYi Micro Hei` 家族名，避免字距异常。
4. 天气小时预报增加“时”，例如 `04时`。
5. 城市页提示缩短为“支持拼音（如 chengdu）或英文城市名。”，减少换行孤字。

### 2.2 油价网络授权等待

cd3 的油价页固定等待 2.2 秒后发请求，可能在车机原生站点注册尚未完成时失败。cd4 改为复用 `Online.qml` 的站点任务队列：

1. 油价页以最高优先级请求第 3 个站点 `www.qiyoujiage.cn`。
2. 等待原生网络层把 `granted` 更新为 `3`。
3. `granted=3` 后才发送 HTTPS 请求。
4. 单次尝试 12 秒超时；HTTPS 失败后再尝试 HTTP。
5. 页面任务结束且没有其他任务时，通知原生层释放站点注册。
6. 若油价请求打断后台天气任务，只取消该任务，不把天气标记为长期失败；进入天气页后会重新请求。

电脑端离屏测试已成功解析实时页面：92# 7.89、95# 8.43、98# 9.63、0# 柴油 7.50 元/升，页面更新日期为 2026-12-25，下轮调价为 2027-01-04。该价格是四川最高零售价采集值，不是每个油站的实时优惠挂牌价。

### 2.3 新闻、百科和浏览器入口

- 首页“新闻”：改为今日头条移动版 `https://m.toutiao.com/`。
- 首页“维基百科”：改为百度百科 `https://baike.baidu.com/`。
- 浏览器地址栏搜索：改为百度移动搜索 `https://m.baidu.com/s?word=...`。
- 浏览器起始页提供：
  - 百度搜索：`https://m.baidu.com/`
  - 今日头条：`https://m.toutiao.com/`
  - 百度百科：`https://baike.baidu.com/`
  - 新浪新闻轻量备用页：`https://news.sina.cn/`

### 2.4 为什么没有直接替换成“国内最小浏览器”

车机环境是 Windows CE ARM，Lysview 的浏览器入口由 `Web.exe` 和车机自带 Qt WebKit 5.1 旧内核组成，并通过共享内存、触摸命令和车机网络注册与主程序通信。QQ 浏览器、UC 浏览器、夸克、百度浏览器等现代国内浏览器没有可直接替换的 Windows CE ARM 车机版本；即使找到第三方 Windows CE 浏览器，也不能直接接入 Lysview 的画面、触摸和网络注册协议。

因此本版采用现实可行方案：**保留车机浏览器内核，替换起始页、搜索、新闻和百科入口为国内可访问页面**，并加入服务端渲染较重、旧内核兼容性通常更好的新浪新闻作为备用。旧 WebKit 对现代网页的 JavaScript、CSS 和 TLS 仍可能不兼容，这是车机硬件/系统年代决定的限制。

## 3. 电脑端校验结果

cd4 已完成：

- 全部 QML 通过 `qmllint 6.12.1` 语法检查，无语法错误；剩余提示主要是旧代码的未限定 ID 和类型推断警告。
- PySide6 离屏 QML 引擎实际加载 `main.qml`，成功渲染 12 张页面截图。
- 油价页通过新的 `Online.fetchPriority` 队列完成实时 HTTPS 读取和 HTML 解析。
- 天气页在油价任务取消后可重新获取数据，每日预报布局无重叠。
- 百度、今日头条、百度百科、新浪新闻和百度移动首页均使用包内 `ca.pem` 测试 HTTPS 可达。
- Homebrew 源通过 `repo-tool.py check`：`all good`。
- Homebrew ZIP 完整性测试通过，索引大小和 SHA256 与包文件一致。
- ZIP 内没有 `._*` AppleDouble 文件或 `.DS_Store`。
- DG/ZZ VBF 解包成功，均包含 `ApplicationVersion=18`、`BuildVersion=v2.1.0-cd4`、油价页、浏览器入口和中文字体；DG/ZZ 解包后的应用载荷一致，仅 VBF 版本字母和头信息不同。
- VBF 打包工具输出 `checksums, offsets and sizes all agree`。

以上是电脑端结构、语法、网络和打包校验，**不等于实车验证**。车机 Qt 5.11/Windows CE 的字体渲染、触摸、TLS、网络授权、音频、CarPlay/Android Auto、重启稳定性和驾驶屏输出仍需实车确认。

## 4. 文件和 SHA256

### Homebrew 包

```text
0x000000B9-2.1.0-cd4.zip
大小：4,195,756 字节
SHA256：bce4a4097c8b1a10169521f14755a9ae88bd55cd4fb1b7b3f37e48b9f51532ba
```

### U 盘备用 VBF

```text
Lysview_v2.1.0-cd4-DG.vbf
大小：5,495,311 字节
SHA256：7f0bbf147cc8162e9bf0bf42d8a6f37676c799e3254a03b8563f66ef244c45c5

Lysview_v2.1.0-cd4-ZZ.vbf
大小：5,495,311 字节
SHA256：c99401da745b0e7aa651d61390533515cfa15ac040820425af95c6ba77ac9777
```

DG 与 ZZ 不要同时放在同一个 U 盘根目录。车上当前 Homebrew/Gracenote 部件为 `31667039/DF`，若没有装过更高 Lysview 版本，优先试 DG；若车机提示“已安装更新版本”，再换 ZZ。

## 5. 方式一：Homebrew 自定义源安装（推荐）

### 5.1 已发布的 GitHub 自定义源

本源已发布到公开 GitHub 仓库：

```text
csco11094995/lysview-chengdu-homebrew
https://github.com/csco11094995/lysview-chengdu-homebrew
https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/spappstore.json
```

仓库根目录直接包含：

```text
spappstore.json
packages/
images/
screenshots/
README.md
INSTALL.zh-CN.md
```

`discoverable=false` 表示它不会出现在 Homebrew 的 Discover 发现页，但可以手动添加。

### 5.2 车机添加源

1. 车机打开 Homebrew / SPAppstore。
2. 进入 **Repositories**。
3. 点 **Add repository**。
4. 优先输入最短地址：`csco11094995/lysview-chengdu-homebrew`。
5. 如果车机不识别短地址，再输入完整仓库地址：`https://github.com/csco11094995/lysview-chengdu-homebrew`；也可直接粘贴上面的 `spappstore.json` raw 地址。
6. 添加后进入 **Apps**，找到 **Lysview 2.1.0-cd4** 并安装。
7. 安装完成后重启车机，或按车机提示重新进入应用列表。

国内网络访问 `raw.githubusercontent.com` 可能不稳定；若车机无法访问 GitHub，需要把同一目录发布到车机可访问的其他 HTTPS 静态托管，或改用 U 盘 VBF。

### 5.3 与旧版/官方源共存

本包与官方 Lysview、QwenPlay 共用 PackageID `0x000000B9`，不要同时安装多个同 ID 应用。若 Homebrew 不显示更新：

1. 在 Homebrew 的 Installed 中查看 Lysview 是否属于其他仓库。
2. 如有“切换仓库/Repository”入口，切换到本自定义源。
3. 如没有，先卸载旧 Lysview，再添加本源安装。
4. 若 U 盘安装过 VBF，Homebrew 可能不接管，可优先用 cd4 VBF 覆盖，或先在车机应用管理中卸载旧版。

## 6. 方式二：U 盘 VBF 备用安装

当前电脑未检测到名为 `USB` 的 U 盘；本次没有写入、格式化或删除任何 U 盘文件，也没有操作外挂 NTFS 硬盘。

需要使用 U 盘时，应先核对设备名、容量和文件系统，再由你确认：

1. U 盘备份数据并格式化为 FAT32；不要整盘格式化带有隐藏分区的旧 U 盘。
2. 只复制一个 cd4 VBF 到 U 盘根目录，不要同时放 DG 和 ZZ。
3. 安全推出 U 盘，插入车机 USB 口。
4. 车辆解锁并通电，按提示安装；过程中不要拔 U 盘或断电。
5. 安装完成后重启车机。

## 7. 已知限制和风险

### 7.1 Android Auto+ 3.6.0 未内嵌升级

Lysview 的 `Auto.exe` 是 aaayd Android Auto+ 3.1.0 的深度改造分支，通过共享内存 `LysviewAuto`、事件 `LysviewAutoNews`、`LysviewAutoWork` 与 `Lysview.exe` 交换画面、触摸、状态和日志。官方 Android Auto+ 3.6.0 是独立程序 `AAProdigy.exe`，PackageID `0x000000DA`，没有 Lysview 适配层。直接覆盖 `Auto.exe` 可能无法通信、黑屏或无声音。

### 7.2 Gracenote 提示

VBF 仍使用部件号 `31667039`，该部件号与 Gracenote 数据库相关。重启后可能再次提示“Gracenote 更新错误/请联系沃尔沃厂家更新”。关闭弹窗后若 Homebrew 和 Lysview 可正常使用，可先观察音乐元数据；若反复出现或影响音乐信息，需要官方 Gracenote 修复盘、VIDA 或沃尔沃专修/4S 处理。官方中国区/澳洲区 Gracenote 包为 `31667039AA`，版本低于车上 `DF`，不建议盲目刷入。

### 7.3 驾驶屏地图投屏

本包不包含驾驶屏地图投屏解锁。车辆为 4S 升级的 12.3 英寸 IDM/DIM 驾驶屏，已确认开通地图投屏后可投到驾驶屏；该功能仍需原厂/诊断仪授权或已验证的第三方方案，不能由本次油价和界面改造开启。

## 8. 实车测试清单

1. 停车、拉手刹后操作，不要在行驶中测试。
2. 在 Homebrew 信息页确认 IHU 为 `3.2`。
3. 车机连接可访问互联网的手机热点。
4. 打开 Lysview，确认中文没有方框、按钮和长文本没有明显截断。
5. 进入“成都油价”，等待网络授权和读取；成功时显示“在线更新成功”。
6. 进入天气页，确认默认成都天气、小时和每日预报无重叠。
7. 打开浏览器起始页，分别测试百度、今日头条、百度百科和新浪新闻；若旧内核打不开，记录具体页面。
8. 测试设置页、车辆页、城市键盘、返回键和主页键。
9. 分别测试 CarPlay / Android Auto 的连接、声音、触摸和退出。
10. 重启车机，确认应用仍可打开、油价和城市设置仍保留，并观察 Gracenote 弹窗是否复发。

## 9. 参考来源

- Lysview 仓库：<https://github.com/Zephyre195/lysviewv2.0>
- Lystic317 原仓库：<https://github.com/Lystic317/lysviewv2.0>
- Homebrew/SPAppstore：<https://github.com/aaayd/SPAppstore>
- Homebrew 自定义源说明：<https://github.com/aaayd/SPAppstore/blob/main/docs/repositories.md>
- Android Auto+ 源码：<https://github.com/aaayd/SensusAndroidAutoPlus>
- 成都油价页：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 四川省发改委成品油价格通知：<https://fgw.sc.gov.cn/sfgw/tzgg/2026/12/24/23d75da8fdd2421eb1fa1cd4fa31ad2b.shtml>
- 文泉驿微米黑字体来源：<https://github.com/anthonyfok/fonts-wqy-microhei>
- Zetakey 嵌入式浏览器说明：<https://zetakey.com/download.php>

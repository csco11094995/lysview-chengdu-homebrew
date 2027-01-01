# Lysview 简体中文 + 国内网页入口自用源

自用修改版 Lysview v2.1.0，当前推荐 **`2.1.0-cd5.4`**，Homebrew `versionCode=23`，仅用于个人车辆测试，不售卖。

## cd5.4 更新

- 按 IHU 3.2 实车全屏可见区域 `748 × 856` 重新压缩首页布局，当前油耗/轮胎状态卡完整显示在空调栏上方。
- 左上角天气入口改为显式半透明磨玻璃填充、1px 描边和随内容收缩的紧凑胶囊；有天气时约 139px，空闲显示“天气”时约 125px，避免覆盖左侧车顶。
- 首页天气胶囊对长天气文案做紧凑化处理（如“大部晴朗”显示为“晴朗”、“雷阵雨”显示为“阵雨”），完整天气文案仍在天气页查看。
- 当前油耗 DSEG7 数字按首字符墨迹做光学左对齐：`1` 不再因段码字体左侧留白而偏右，数字与单位整体和“当前油耗”标题左缘对齐。
- 天气源优先使用无需 Referer 的国内镜像 `t.weather.itboy.net`、`t.weather.sojson.com`，随后回退中国天气网官方接口和 Open-Meteo；失败时显示具体原因和来源。
- 设置 → 手机页压缩 Android Auto 等单行高度，底部说明移到面板下方，不再遮挡 Android Auto 选项。
- 保留 cd5.3 的油耗单位兼容、平均油耗/平均车速拆分、DSEG7 数字、CarPlay 保守恢复、轮胎状态、车门/后备箱提醒、油价、国内网页入口和内嵌 AA+ 3.1.0。

> 电脑端已用 Qt6/PySide6 按实车 `748 × 856` 几何完成离屏模拟：cd5.4 专项脚本退出码 0，`simulate_cd53.py` 全量回归 119 项 PASS；最终 ZIP 解包后从包内 `qml/` 复测也通过。真实点火/灯光信号、油耗缩放、轮胎字节含义、车机网络/DNS、旧 Qt 5.1/ARM 渲染性能、倒车恢复速度和 CarPlay 花屏恢复仍需实车确认。

## 截图（cd5.4 电脑端离屏渲染，非车机实拍）

![cd5.4 深色首页：紧凑天气胶囊与油耗对齐](https://aka.doubaocdn.com/s/dD1gyWe4dK)

![cd5.4 浅色首页](https://aka.doubaocdn.com/s/HbswtaInAU)

![cd5.4 天气胶囊放大](https://aka.doubaocdn.com/s/wGiftiu7WW)

![cd5.4 当前油耗数字与标题对齐](https://aka.doubaocdn.com/s/8YQUUuFaPx)

## cd5.3 更新（历史）

- 天气优先接入中国天气网网页接口；失败、超时或解析异常时自动回退 Open-Meteo。
- 油耗单位未知时按中国市场 `L/100 km` 兼容显示；无油耗数据时诚实降级到平均油耗或平均车速，不再把车速伪装成油耗。
- 车辆状态页续航大数字改为 DSEG7 Classic Bold 液晶粗体，并与“公里续航”右对齐；四位续航自动缩窄，避免压住车辆图。
- 首页续航卡右侧“车况 / 全部关闭”状态块下移，与左侧续航数字按同一垂直中心对齐。
- 首页时钟、续航、油耗、天气温度与预报、车辆行程数值、Android Auto 数值和车门计数等数字统一使用 DSEG7 Classic Bold；中文、单位和符号继续使用文泉驿字体，降低旧车机缺字风险。
- CarPlay 倒车恢复增加状态边沿复查、全屏几何重试、视频会话/关键帧重置和设置内手动恢复按钮；该方案为保守恢复，不保证根治绿/紫花屏。

## 车机更新

已安装 cd5.3 或更早版本时，优先在 Homebrew / SPAppstore 中选择 **Update / 更新**，不要先卸载。同 PackageID `0x000000B9`、versionCode 升到 `23` 会被识别为覆盖更新，通常保留 `data` 目录。

1. 车机连接可访问 GitHub 的热点或 Wi-Fi。
2. 打开 Homebrew → Repositories，确认已添加 `csco11094995/lysview-chengdu-homebrew`。
3. 回 Apps / Installed 下拉刷新。
4. 选择 **Lysview 2.1.0-cd5.4 → Update / 更新**。
5. 完成后按提示重启 Lysview；界面未变化则重启车机。

只有 Homebrew 不显示更新、下载/校验反复失败、同 ID 来源冲突或 Homebrew 不接管 U 盘安装版时，才考虑卸载重装。详细步骤见 `INSTALL.zh-CN.md`。

## 版本校验

- PackageID：`0x000000B9`
- 版本：`2.1.0-cd5.4`
- versionCode：`23`
- 适用 IHU：`3.2`
- 大小：4,811,939 字节
- SHA256：`4f798bf005d5b970550c79debeb097ba0780057c25ce407b55209e8b751010c4`
- 下载（GitHub 源内托管）：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/packages/0x000000B9-2.1.0-cd5.4.zip>
- 索引中的下载地址为相对路径 `packages/0x000000B9-2.1.0-cd5.4.zip`，与 cd4/cd5.2/cd5.3 的可安装方式一致。

## 限制

- 2019 款 S90 智逸大概率为间接式胎压报警，原车可能不提供四轮 kPa；cd5.4 不伪造胎压。
- 油耗和平均车速的 0.1 缩放仍需实车仪表对照。
- 国内天气镜像在电脑端无需 Referer；车机旧 Qt XHR、HTTP 明文、DNS 和热点网络是否允许访问仍需实车验证，失败会继续回退官方源和 Open-Meteo。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页、字体渲染和浏览器兼容性有限。
- 本项目与沃尔沃、苹果、百度、今日头条、新浪均无关联。

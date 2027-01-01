# Lysview v2.1.0-cd5.4 安装与更新说明

## 1. 版本信息

- 版本：`2.1.0-cd5.4`
- versionCode：`23`
- PackageID：`0x000000B9`（与 cd4/cd5/cd5.2/cd5.3 相同）
- 适用 IHU：`3.2`
- 包大小：4,811,939 字节
- SHA256：`4f798bf005d5b970550c79debeb097ba0780057c25ce407b55209e8b751010c4`
- 下载地址（GitHub 源内托管）：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/packages/0x000000B9-2.1.0-cd5.4.zip>
- 索引下载地址：`packages/0x000000B9-2.1.0-cd5.4.zip`（相对仓库索引，与 cd4/cd5.2/cd5.3 相同）
- 仓库索引：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/spappstore.json>

同 PackageID 且 versionCode 从 22 升到 23，Homebrew / SPAppstore 应识别为 **Update（更新）**。更新通常保留应用旁边的 `data` 文件夹，城市、学习基线和本地设置不需要重新配置；不要先卸载。

## 2. 车机在线更新步骤

1. 车辆解锁通电，挂 P 挡、拉手刹，在停车状态操作。
2. 车机连接可访问 GitHub 的手机热点或 Wi-Fi。若手机用移动流量能打开下载链接、但车机报 `name lookup: no answer, error -2`，这是车机/热点侧 DNS 解析失败，不是 ZIP 损坏；可切换另一个手机热点、关闭热点上的 VPN/代理，或更换运营商热点后重试。
3. 打开 **Homebrew / SPAppstore**。
4. 进入 **Repositories / 仓库**，确认已有：

```text
csco11094995/lysview-chengdu-homebrew
```

若没有，点击 **Add repository / 添加仓库**，输入：

```text
csco11094995/lysview-chengdu-homebrew
```

也可以直接添加索引地址：

```text
https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/spappstore.json
```

5. 回到 **Apps / Installed**，下拉刷新或重新进入仓库页面。
6. 找到 **Lysview 2.1.0-cd5.4**，确认 versionCode 为 `23`。
7. 点击 **Update / 更新 / Install**。
8. 安装完成后按提示重启 Lysview；若界面没有变化，再重启一次车机。

## 3. 只看到 cd5.3 或更早版本、看不到 cd5.4 时

不要先卸载，按顺序排查：

1. 在 Repositories 中刷新该源，或退出 Homebrew 后重新打开。
2. 手机浏览器打开仓库索引地址，确认远端已经是 `2.1.0-cd5.4` 和 `versionCode: 23`。
3. 等待 5–10 分钟，排除 GitHub raw 或 CDN 缓存。
4. 确认当前 Lysview 属于 `csco11094995/lysview-chengdu-homebrew`，不是官方源或同名源。
5. 若提示同 ID 来自其他仓库，先切换或选择本仓库；没有切换入口时再考虑卸载重装。
6. 下载中断时，删除 Homebrew 下载缓存中的半成品包后重试；不要手动解压 ZIP 到车机目录。

## 4. cd5.4 更新内容

### 实车全屏布局

1. 按 IHU 3.2 全屏可见区域 `748 × 856` 重排首页，车辆图、CarPlay/续航卡、油耗/轮胎卡不再被底部空调栏遮挡。
2. 天气胶囊改为显式半透明磨玻璃填充、细边框和固定高度，避免旧 Qt 主题色或 PNG 合成异常形成白块。
3. 天气胶囊宽度随内容收缩：有天气时约 139px，空闲“天气”约 125px；长天气文案在首页使用紧凑写法，完整文案保留在天气页。
4. 当前油耗数字按 DSEG7 段码字体的首字符墨迹偏移做左对齐，`13.4` 等数值的视觉左缘与“当前油耗”标题对齐；单位跟随数字移动。
5. 设置 → 手机页压缩行高，底部说明移到面板下方，不再遮挡 Android Auto 选项。

### 天气源与诊断

1. 优先请求无需 Referer 的中国天气网国内镜像 `t.weather.itboy.net` 和 `t.weather.sojson.com`。
2. 镜像失败后继续尝试中国天气网官方接口，再回退 Open-Meteo。
3. 天气页保留来源说明；全部失败时显示具体错误原因，便于区分 DNS、HTTP 403、超时或解析失败。

### 保留功能

1. 油耗单位原始值未知（unit=4）时，仅在数值合理的情况下按中国市场 `L/100 km` 和十分位换算兼容显示。
2. 瞬时油耗缺失时，首页降级显示平均油耗；平均油耗也缺失时显示平均车速，不再把车速伪装成油耗。
3. 车辆状态页拆分当前油耗、平均油耗和平均车速，避免平均油耗行错误显示 `km/h`。
4. 保留 DSEG7 Classic Bold 液晶数字、四轮胎状态、车门/后备箱顶部下拉横幅、成都油价、简体中文、国内网页入口、内嵌 AA+ 3.1.0 和 CarPlay 保守恢复。
5. CarPlay 倒车恢复继续使用状态边沿复查、全屏几何重试、视频会话/关键帧重置和设置内手动恢复按钮；该方案为保守恢复，不保证根治绿/紫花屏。

## 5. 电脑端测试记录

- 最终 ZIP 共 138 个文件，`zipfile.testzip()` 完整性测试通过。
- ZIP 内无 `.DS_Store` 或 `._*` AppleDouble 文件。
- cd5.4 专项模拟按实车 `748 × 856` 几何运行，退出码 0，报告末尾为 `ALL CD5.4 SIMULATION CHECKS PASSED: 74 lines`。
- cd5.3 全量回归 `simulate_cd53.py`：119 项 PASS。
- 从最终 ZIP 解包后直接加载包内 `qml/main.qml` 复测：cd5.4 专项模拟通过。
- 新增天气长文案/负温度宽度断言、`1`/其他数字/`--` 的油耗墨迹对齐断言，以及单位跟随断言。

以上是电脑端模拟、解包和结构校验，不等于实车验证。DSEG 字体在旧 Qt 5.1/Windows CE ARM 上的渲染与性能、车机网络/DNS/HTTP 明文访问、油耗信号上报、轮胎字节含义、倒车恢复耗时和 CarPlay 花屏恢复仍需在停车状态下实车观察。

## 6. 什么时候才卸载重装

仅在以下情况考虑：

- Homebrew 明确提示同 PackageID 冲突且无法切换仓库；
- 下载或校验反复失败，换网络后仍失败；
- 在线更新后无法启动、黑屏或持续崩溃；
- 当前 cd4 是 U 盘 VBF 安装，Homebrew 不接管该应用。

卸载会删除应用目录和 `data`。重装后需重新选择城市；若车辆页学习基线丢失，需要在车门、车窗、天窗全部关闭后重新学习。

## 7. 已知限制

- 2019 款 S90 智逸在中国市场大概率为间接式胎压报警，原车可能不提供四轮 kPa；本版不伪造胎压。
- 油耗和平均车速的 0.1 缩放仍需实车原始值与仪表对照。
- 国内天气镜像在电脑端无需 Referer；车机旧 Qt XHR、HTTP 明文、DNS 和热点网络是否允许访问仍未实车验证，失败会继续回退官方源和 Open-Meteo。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页和浏览器兼容性有限。
- 若以后使用 U 盘 VBF，部件号 `31667039` 可能再次触发 Gracenote 更新提示；关闭后不影响基本使用时可先观察音乐元数据。
- 本包仅自用，不售卖；与沃尔沃、苹果、百度、今日头条、新浪均无关联。

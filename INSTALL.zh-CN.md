# Lysview v2.1.0-cd5.3 安装与更新说明

## 1. 版本信息

- 版本：`2.1.0-cd5.3`
- versionCode：`22`
- PackageID：`0x000000B9`（与 cd4/cd5/cd5.2 相同）
- 适用 IHU：`3.2`
- 包大小：4,809,648 字节
- SHA256：`ee605e266fa2edb001f3825434885046b58b5f30769921979afaba1e4e87fb3d`
- 下载地址（GitHub 源内托管）：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/packages/0x000000B9-2.1.0-cd5.3.zip>
- 索引下载地址：`packages/0x000000B9-2.1.0-cd5.3.zip`（相对仓库索引，与 cd4/cd5.2 相同）
- 仓库索引：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/spappstore.json>

同 PackageID 且 versionCode 从 21 升到 22，Homebrew / SPAppstore 应识别为 **Update（更新）**。更新通常保留应用旁边的 `data` 文件夹，城市、学习基线和本地设置不需要重新配置；不要先卸载。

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
6. 找到 **Lysview 2.1.0-cd5.3**，确认 versionCode 为 `22`。
7. 点击 **Update / 更新 / Install**。
8. 安装完成后按提示重启 Lysview；若界面没有变化，再重启一次车机。

## 3. 只看到 cd5.2 或更早版本、看不到 cd5.3 时

不要先卸载，按顺序排查：

1. 在 Repositories 中刷新该源，或退出 Homebrew 后重新打开。
2. 手机浏览器打开仓库索引地址，确认远端已经是 `2.1.0-cd5.3` 和 `versionCode: 22`。
3. 等待 5–10 分钟，排除 GitHub raw 或 CDN 缓存。
4. 确认当前 Lysview 属于 `csco11094995/lysview-chengdu-homebrew`，不是官方源或同名源。
5. 若提示同 ID 来自其他仓库，先切换或选择本仓库；没有切换入口时再考虑卸载重装。
6. 下载中断时，删除 Homebrew 下载缓存中的半成品包后重试；不要手动解压 ZIP 到车机目录。

## 4. cd5.3 更新内容

### 天气与油耗

1. 天气优先使用中国天气网网页接口，失败、超时或解析异常时自动回退 Open-Meteo。
2. 中国天气网源展示今日高低温、湿度、气压、能见度等可获得指标；Open-Meteo 兜底页展示逐小时温度、降水概率和多日预报。
3. 油耗单位原始值未知（unit=4）时，仅在数值合理的情况下按中国市场 `L/100 km` 和十分位换算兼容显示。
4. 瞬时油耗缺失时，首页降级显示平均油耗；平均油耗也缺失时显示平均车速，不再把车速伪装成油耗。
5. 车辆状态页拆分当前油耗、平均油耗和平均车速，避免平均油耗行错误显示 `km/h`。

### 数字字体与布局

1. 全局数字展示使用 DSEG7 Classic Bold 液晶粗体，覆盖首页时钟/续航/油耗、天气温度与预报、车辆行程数值、Android Auto 数值和车门计数。
2. 中文、单位和符号继续使用文泉驿/UI 字体；`NumberText.qml` 会把数字、小数点、冒号、负号与中文单位分段渲染，降低缺字风险。
3. 车辆状态页续航数字与“公里续航”右对齐；三位数字使用 76px，四位续航自动缩到 56px，避免压住车辆图。
4. 首页续航卡右侧“车况 / 全部关闭”状态块下移，与左侧 `290` 等续航数字按垂直中心对齐。

### CarPlay 与其他保留功能

1. CarPlay 倒车恢复增加状态边沿复查、全屏几何重试、视频会话/关键帧重置和设置内手动恢复按钮。
2. 手动恢复使用未占用的 `command(43)`，不会与位置学习的 `command(42)` 冲突。
3. 保留四轮胎状态图标和“检查左前/右前/左后/右后”等提示；不把状态字节冒充为四轮 kPa。
4. 保留车门/后备箱顶部下拉横幅：开门后下滑显示、约 5 秒收成顶部小条、门未关时每 30 秒重复提醒，点击进入车辆状态页。
5. 保留成都油价、简体中文、国内网页入口、内嵌 AA+ 3.1.0 和设置 → 主页应用入口。

## 5. 电脑端测试记录

- 最终 ZIP 共 138 个文件，`unzip -t` / `zipfile.testzip()` 完整性测试通过。
- ZIP 内无 `.DS_Store` 或 `._*` AppleDouble 文件。
- 源码离屏模拟：119 项检查全部 PASS。
- 从最终 ZIP 解包后直接加载包内 `qml/main.qml` 复测：119 项检查全部 PASS。
- 续航卡对齐几何断言：左侧续航数字中心与右侧状态块中心均为续航卡内 `77.0px`。
- GitHub `packages/` 中的 ZIP 已重新下载校验，文件大小和 SHA256 与本地最终 ZIP 一致；索引已改为 GitHub 源内相对地址。

以上是电脑端模拟、解包和结构校验，不等于实车验证。DSEG 字体在旧 Qt 5.1/Windows CE ARM 上的渲染与性能、中国天气网 Referer/DNS、油耗信号上报、轮胎字节含义、倒车恢复耗时和 CarPlay 花屏恢复仍需在停车状态下实车观察。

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
- 中国天气网 `d1.weather.com.cn` 在电脑端不带 Referer 会返回 403；车机旧 Qt XHR 是否允许发送 Referer 未验证，失败会自动回退 Open-Meteo。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页和浏览器兼容性有限。
- 若以后使用 U 盘 VBF，部件号 `31667039` 可能再次触发 Gracenote 更新提示；关闭后不影响基本使用时可先观察音乐元数据。
- 本包仅自用，不售卖；与沃尔沃、苹果、百度、今日头条、新浪均无关联。

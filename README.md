# Lysview 成都油价 + 简体中文 + 国内网页入口自用源

自用修改版 Lysview v2.1.0，当前推荐 **`2.1.0-cd5.2`**，Homebrew `versionCode=21`，仅用于个人车辆测试，不售卖。

## cd5.2 更新

- 精修首页车辆主图边缘，减少车顶、后视镜、轮胎、轮拱和车身外围的白边、锯齿与背景混入。
- 续航卡片的大号数字与 `km` / `mi` 单位按基线对齐。
- 当前油耗卡片的大号数字与 `l/100 km` 单位按基线对齐。
- 修复设置 → 车辆页诊断文本在车机旧版 Qt 5.1 / `import QtQuick 2.0` 下可能加载失败的兼容性问题。
- 保留四轮胎状态、当前/平均油耗与平均车速拆分、车门/后备箱顶部下拉提醒、倒车恢复优化和设置 → 主页应用入口。
- 保留成都油价、简体中文、国内网页入口和内嵌 AA+ 3.1.0；本版不包含“附近加油站”功能。

> 电脑端已用 Qt 6 和 Qt 5.15（正式 `import QtQuick 2.0`）完成离屏回归；真实点火/灯光信号、油耗缩放、轮胎字节含义、倒车恢复速度和车门横幅性能仍需实车确认。

## 截图（电脑端离屏渲染，非车机实拍）

![cd5.2 首页：续航与油耗单位对齐](https://aka.doubaocdn.com/s/pEjLWUjIzq)

![cd5.2 轮胎警告与低续航](https://aka.doubaocdn.com/s/YgfF4otbvE)

![cd5.2 车门未关顶部横幅](https://aka.doubaocdn.com/s/68aq5U8H1J)

![cd5.2 车辆状态页：油耗与平均车速拆分](https://aka.doubaocdn.com/s/tezcPPLnDG)

![cd5.2 设置主页应用入口](https://aka.doubaocdn.com/s/3cb7Z1koub)

## 车机更新

已安装 cd4 或 cd5 时，优先在 Homebrew / SPAppstore 中选择 **Update / 更新**，不要先卸载。同 PackageID `0x000000B9`、versionCode 升到 `21` 会被识别为覆盖更新，通常保留 `data` 目录。

1. 车机连接可访问 GitHub 的热点或 Wi-Fi。
2. 打开 Homebrew → Repositories，确认已添加 `csco11094995/lysview-chengdu-homebrew`。
3. 回 Apps / Installed 下拉刷新。
4. 选择 **Lysview 2.1.0-cd5.2 → Update / 更新**。
5. 完成后按提示重启 Lysview；界面未变化则重启车机。

只有 Homebrew 不显示更新、下载/校验反复失败、同 ID 来源冲突或 Homebrew 不接管 U 盘安装版时，才考虑卸载重装。详细步骤见 `INSTALL.zh-CN.md`。

## 版本校验

- PackageID：`0x000000B9`
- 版本：`2.1.0-cd5.2`
- versionCode：`21`
- 适用 IHU：`3.2`
- 大小：4,800,262 字节
- SHA256：`7694884565a5708b36a8e5d0da9e3c9b97af37d03988a8121e4f4987025c3f56`
- 下载（GitHub 源内托管）：<https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/packages/0x000000B9-2.1.0-cd5.2.zip>
- 索引中的下载地址为相对路径 `packages/0x000000B9-2.1.0-cd5.2.zip`，与 cd4 的可安装方式一致。

## 限制

- 2019 款 S90 智逸大概率为间接式胎压报警，原车可能不提供四轮 kPa；cd5.2 不伪造胎压。
- 油耗和平均车速的 0.1 缩放仍需实车仪表对照。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页和浏览器兼容性有限。
- 本项目与沃尔沃、苹果、百度、今日头条、新浪均无关联。

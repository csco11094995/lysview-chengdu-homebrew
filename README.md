# Lysview 成都油价 + 简体中文 + 国内网页入口自用源

自用修改版 Lysview v2.1.0，当前推荐 **`2.1.0-cd5`**，Homebrew `versionCode=19`，仅用于个人车辆测试，不售卖。

## cd5 更新

- 修复车辆状态页把车速单位 `km/h` 误显示到“平均油耗”行的问题；平均油耗为空时显示“未上报”，不再用车速兜底。
- 拆分当前油耗、平均油耗、平均车速；疑似 0.1 km/h 原始值会做防错换算，例如 `256` 显示为 `25.6 km/h`。
- “轮胎”改为“轮胎状态”，避免把状态字节误称为四轮 kPa 胎压；设置 → 车辆页新增原始诊断。
- 缩短倒车影像结束后恢复 Lysview 全屏的软件等待：摄像头场景防抖由约 1000ms 降到 250ms，轮询由 250ms 提到 40ms，CarPlay 陈旧状态等待由 3000ms 降到 350ms。
- 保留成都油价、简体中文、国内网页入口和内嵌 AA+ 3.1.0；本版不包含“附近加油站”功能。

> 倒车恢复速度仍受车机 SystemUI、摄像头进程、CarPlay/Android Auto 和车机性能影响；电脑端只完成编译、QML 模拟和状态机验证，真实耗时需实车确认。

## 截图（电脑端离屏渲染，非车机实拍）

![车辆状态页](https://aka.doubaocdn.com/s/BikrPanw8s)

![油耗缺失时车速独立显示](https://aka.doubaocdn.com/s/t7VGgSjWL9)

![车辆原始诊断](https://aka.doubaocdn.com/s/gVbZbKBZJA)

![首页](https://aka.doubaocdn.com/s/6KucMqCxBU)

## 车机更新

已安装 cd4 时优先在 Homebrew / SPAppstore 中选择 **Update / 更新**，不要先卸载。同 PackageID `0x000000B9`、versionCode 18→19 会被识别为覆盖更新，通常保留 `data` 目录。

1. 车机连接可访问 GitHub 的热点或 Wi-Fi。
2. 打开 Homebrew → Repositories，确认已添加 `csco11094995/lysview-chengdu-homebrew`。
3. 回 Apps / Installed 下拉刷新。
4. 选择 **Lysview 2.1.0-cd5 → Update / 更新**。
5. 完成后按提示重启 Lysview；界面未变化则重启车机。

只有 Homebrew 不显示更新、下载/校验反复失败、同 ID 来源冲突或 Homebrew 不接管 U 盘安装版时，才考虑卸载重装。详细步骤见 `INSTALL.zh-CN.md`。

## 版本校验

- PackageID：`0x000000B9`
- 版本：`2.1.0-cd5`
- versionCode：`19`
- 适用 IHU：`3.2`
- 大小：4,176,201 字节
- SHA256：`ae496e8f10daf1a86f8bfa6d3f6f64772e6a2c7611028b868356891a86ae27ec`

## 限制

- 2019 款 S90 智逸大概率为间接式胎压报警，原车可能不提供四轮 kPa；cd5 不伪造胎压。
- 油耗和平均车速的 0.1 缩放仍需实车仪表对照。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页和浏览器兼容性有限。
- 本项目与沃尔沃、苹果、百度、今日头条、新浪均无关联。

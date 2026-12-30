# Lysview v2.1.0-cd5 安装与更新说明

## 1. 结论：cd4 优先在线更新，不要先卸载

- 版本：`2.1.0-cd5`
- versionCode：`19`
- PackageID：`0x000000B9`（与 cd4 相同）
- 适用 IHU：`3.2`
- 包大小：4,176,201 字节
- SHA256：`ae496e8f10daf1a86f8bfa6d3f6f64772e6a2c7611028b868356891a86ae27ec`

同 PackageID 且 versionCode 从 18 升到 19，Homebrew 应识别为 Update。更新通常保留应用旁边的 `data` 文件夹，城市、油价、学习基线等设置不需要重新配置。卸载会删除整个应用目录和 `data`，因此不要作为首选。

## 2. Homebrew 在线更新步骤

1. 车辆解锁通电，挂 P 挡、拉手刹，在停车状态操作。
2. 车机连接可访问 GitHub 的手机热点或 Wi-Fi。
3. 打开 **Homebrew / SPAppstore**。
4. 进入 **Repositories / 仓库**，确认已有：

```text
csco11094995/lysview-chengdu-homebrew
```

若没有，点 **Add repository / 添加仓库**，输入 `csco11094995/lysview-chengdu-homebrew`，或输入：

```text
https://raw.githubusercontent.com/csco11094995/lysview-chengdu-homebrew/main/spappstore.json
```

5. 回到 **Apps / Installed**，下拉刷新或重新进入仓库。
6. 找到 **Lysview 2.1.0-cd5**，确认 versionCode 为 `19`。
7. 点击 **Update / 更新 / Install**。
8. 安装完成后按提示重启 Lysview；若界面没有变化，再重启一次车机。

## 3. 只看到 cd4、看不到 cd5 时

不要先卸载，按顺序排查：

1. 在 Repositories 中刷新该源，或退出 Homebrew 重开。
2. 手机浏览器打开 `spappstore.json`，确认远端已是 `2.1.0-cd5` 和 `versionCode: 19`。
3. 等待 5–10 分钟，排除 GitHub raw 或 CDN 缓存。
4. 在 Installed 中确认当前 Lysview 属于 `csco11094995/lysview-chengdu-homebrew`，不是官方源或同名源。
5. 若提示同 ID 来自其他仓库，先切换/选择本仓库；没有切换入口时再考虑卸载重装。
6. 下载中断时删除 Homebrew 下载缓存中的半成品包后重试，不要手动解压 ZIP 到车机目录。

## 4. 什么时候才卸载重装

仅在以下情况考虑：

- Homebrew 明确提示同 PackageID 冲突且无法切换仓库；
- 下载或校验反复失败，换网络后仍失败；
- 在线更新后无法启动、黑屏或持续崩溃；
- cd4 是 U 盘 VBF 安装，Homebrew 不接管该应用。

卸载会删除应用目录和 `data`。重装后需重新选择城市；若车辆页学习基线丢失，需要在车门、车窗、天窗全部关闭后重新学习。

## 5. cd5 修复内容

### 车辆状态页

1. 修复“平均油耗”行错误显示 `256 km/h`：cd4 在油耗为空时用车速兜底并把两项拼在同一行。
2. 拆成当前油耗、平均油耗、平均车速三行；油耗未上报时显示“未上报”。
3. 平均车速疑似按 0.1 km/h 上报，原始值 `256` 防错显示为 `25.6 km/h`，仍需实车仪表对照。
4. “轮胎”改为“轮胎状态”；当前字节更像报警状态/基线差异，不显示未经证实的 kPa。
5. **设置 → 车辆** 新增胎压/行程原始字节诊断，供下次实车拍照确认。

### 倒车恢复延迟

cd5 将摄像头场景结束后的恢复防抖从约 1000ms 降到 250ms，状态轮询从 250ms 提高到 40ms，CarPlay 陈旧状态等待从 3000ms 缩短到 350ms；电话/消息等其他忙碌场景仍保留保守等待。

电脑端不能复现车机 SystemUI 和摄像头退出耗时，因此不能保证达到原生约 0.5 秒。请分别在不连手机、CarPlay、Android Auto 三种情况下挂 R 挡再挂 D 挡测试，并观察是否误弹全屏、黑屏、声音异常或影响倒车影像。

## 6. 电脑端校验

- `zig` 工具链重新编译 `Lysview.exe`、`Web.exe`、`Auto.exe` 成功。
- 最终 ZIP `unzip -t` 完整性测试通过。
- `ManifestFile.ini` 为 `ApplicationVersion = 19`、`BuildVersion = "v2.1.0-cd5"`。
- PySide6 离屏 QML 加载最终 ZIP 解包内容，断言通过：轮胎行名为“轮胎状态”；正常样本显示当前油耗 `12.3 l/100 km`、平均油耗 `7.9 l/100 km`、平均车速 `25.6 km/h`；油耗缺失时平均油耗为“未上报”，车速独立显示且油耗行不再出现 `km/h`。
- `qmllint` 退出码为 0，剩余为旧代码已有的未限定 ID、`var` 作用域等警告。
- ZIP 内无 `.DS_Store` 或 `._*` AppleDouble 文件。
- SPAppstore `repo-tool.py check` 对发布索引校验为 `all good`。

这些是电脑端编译、模拟和结构校验，不等于实车验证。

## 7. U 盘 VBF 备用方案

本次优先发布 Homebrew ZIP。若在线更新失败且需要 U 盘 VBF，应另行生成并校验 cd5 的 DG/ZZ VBF；不要把 cd4 的 VBF 当作 cd5 使用。U 盘格式化、拷贝、写入和刷写前必须先核对设备名、容量、文件系统并备份数据；U 盘根目录不要同时放 DG 和 ZZ 两个 VBF。

## 8. 已知限制

- 2019 款 S90 智逸在中国市场大概率为间接式胎压报警，原车可能不提供四轮 kPa；cd5 不伪造胎压。
- 油耗和平均车速的 0.1 缩放仍需实车原始值与仪表对照。
- 车机为 Windows CE ARM + 旧版 Qt/WebKit，现代网页和浏览器兼容性有限。
- 若以后使用 U 盘 VBF，部件号 `31667039` 可能再次触发 Gracenote 更新提示；关闭后不影响基本使用时可先观察音乐元数据。
- 本包仅自用，不售卖；与沃尔沃、苹果、百度、今日头条、新浪均无关联。

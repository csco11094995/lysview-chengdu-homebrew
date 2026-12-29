# Lysview Chengdu Oil + 中文界面自用源

自用修改版 Lysview v2.1.0（`2.1.0-cd3`）：

- 成都 92#/95#/98#/0# 柴油油价页，在线读取四川成都价格并提供离线兜底；
- 主要界面简体中文；
- 内置文泉驿微米黑字体，避免车机缺字显示方框；
- 天气默认成都，城市搜索支持拼音；
- 未升级内嵌 Android Auto+，仍为 3.1.0。

## 安装

1. 把本目录**里面的全部内容**发布到任意支持 HTTPS 的静态托管，例如 GitHub 公开仓库。
2. 确保仓库根目录能直接看到 `spappstore.json`、`packages/`、`images/`。
3. 在车机 Homebrew / SPAppstore 中打开 **Repositories → Add repository**。
4. 输入 `用户名/仓库名` 或本目录的完整 HTTPS 地址。
5. 在 **Apps** 中安装 **Lysview**。

## 版本信息

- 包 ID：`0x000000B9`
- 版本：`2.1.0-cd3`
- versionCode：`17`
- 适用：IHU 3.2
- 油价来源：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 价格为四川最高零售价采集值，不是单个加油站的实时优惠价。

## 注意

- 本包只修改油价、天气/城市界面和 QML 中文字体；未升级内嵌 Android Auto+。
- 与官方 Lysview、QwenPlay 共用 PackageID `0x000000B9`，不要混装。
- 车机自带键盘是 QWERTY，没有中文输入法；城市搜索可输入拼音，例如 `chengdu`。
- 完整安装与实车测试说明见 `INSTALL.zh-CN.md`。

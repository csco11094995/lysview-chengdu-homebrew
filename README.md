# Lysview Chengdu Oil self-use

自用修改版 Lysview v2.1.0（`2.1.0-cd2`），把英国油价页改为四川成都油价页。

## 安装

1. 把本仓库全部内容发布到任意支持 HTTPS 的静态托管，例如 GitHub 公开仓库。
2. 在车机 Homebrew / SPAppstore 中打开 **Repositories → Add repository**。
3. 输入 `用户名/仓库名` 或本目录的完整 HTTPS 地址。
4. 在 **Apps** 中安装 **Lysview**。

仓库根目录必须能直接看到 `spappstore.json`。

## 说明

- 包 ID：`0x000000B9`
- 版本：`2.1.0-cd2`，versionCode `16`
- 适用：IHU 3.2
- 油价来源：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 价格为四川最高零售价采集值，不是单个加油站的实时优惠价。
- 本包只修改油价页面和对应原生站点注册，未升级内嵌 Android Auto+；内嵌版本仍为 3.1.0。
- 与官方 Lysview、QwenPlay 共用 PackageID `0x000000B9`，不要混装。

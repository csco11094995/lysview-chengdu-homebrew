# Lysview 成都油价 + 简体中文 + 国内网页入口自用源

自用修改版 Lysview v2.1.0（`2.1.0-cd4`，versionCode `18`），仅用于个人车辆测试，不售卖。

## 本版内容

- 成都 92#、95#、98#、0# 柴油油价页，在线读取四川成都价格，失败时使用内置价格兜底。
- 油价请求复用 Homebrew/车机原生站点注册队列：等待 `granted=3` 后再发请求，单次尝试 12 秒超时，结束后释放站点。
- 主要界面简体中文，内置文泉驿微米黑字体，减少车机缺字方框。
- 天气默认成都，城市搜索支持拼音，并提供“直接选择成都”。
- 首页“新闻”改为今日头条移动版，“维基百科”改为百度百科。
- 浏览器起始页提供百度搜索、今日头条、百度百科和轻量新浪新闻入口。
- 浏览器仍使用车机自带的旧版 Qt WebKit 引擎；没有可直接替换的国内现代浏览器 Windows CE ARM 安装包。
- 未升级内嵌 Android Auto+，仍为 3.1.0；官方独立 Android Auto+ 3.6.0 不能直接覆盖 `Auto.exe`。

## 截图（电脑端离屏渲染，非车机实拍）

![首页](screenshots/01-home.png)

![成都油价](screenshots/02-fuel-chengdu.png)

![成都天气](screenshots/03-weather-chengdu.png)

![国内网页入口](screenshots/09-browser-china.png)

## 车机安装

1. 本源已发布：`csco11094995/lysview-chengdu-homebrew`（公开仓库，`discoverable=false`，需手动添加）。
2. 车机打开 Homebrew / SPAppstore。
3. 进入 **Repositories → Add repository**。
4. 优先输入 `csco11094995/lysview-chengdu-homebrew`；不识别时输入 `https://github.com/csco11094995/lysview-chengdu-homebrew` 或 raw 索引地址。
5. 在 **Apps** 中安装 **Lysview 2.1.0-cd4**。

如果车机已经安装过同 PackageID 的 Lysview，Homebrew 可能不会自动接管；可先在 Homebrew 的 Installed 中切换源或卸载旧版，再安装本包。U 盘 VBF 是备用方案，详见 `INSTALL.zh-CN.md`。

## 版本信息

- PackageID：`0x000000B9`
- 版本：`2.1.0-cd4`
- versionCode：`18`
- 适用 IHU：`3.2`
- 油价来源：<https://www.qiyoujiage.cn/sichuan/chengdu/>
- 价格为四川最高零售价采集值，不是单个加油站的实时优惠挂牌价。

## 重要限制

- 本包只做自用测试，尚未完成实车最终验证。
- 车机是 Windows CE ARM + 旧版 Qt/WebKit 环境，QQ 浏览器、UC 浏览器、夸克等现代国内浏览器没有可直接替换的车机版本。
- 今日头条、百度百科等现代网页在旧 WebKit 上可能排版异常或无法打开；若遇到，可改用浏览器起始页中的新浪新闻或百度移动版。
- VBF 仍使用部件号 `31667039`，重启后可能再次出现 Gracenote 更新提示；关闭后若 Homebrew/Lysview 可正常使用，可先观察音乐元数据。
- 本项目与沃尔沃、苹果、百度、今日头条、新浪均无关联。

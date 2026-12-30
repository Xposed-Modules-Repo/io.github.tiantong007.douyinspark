# 抖音续火花cc · Lite

<p align="center">
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/repository.svg" height="32" alt="仓库地址"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases/latest"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/lite_version.svg" height="32" alt="最新版本"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases/latest"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/lite_downloads.svg" height="32" alt="本仓附件总下载量"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/stargazers"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/stars.svg" height="32" alt="主仓 Star"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/issues.svg" height="32" alt="主仓未关闭的问题"></a>
</p>

| 版本 | 应用名称 | 主要功能 | 操作 |
|:---:|---|---|:---:|
| <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/lite.svg" width="78" alt="Lite"></a> | **抖音续火花cc** | 自动续火花<br>会话名单、文案模板、定时唤醒与补发 | <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=lite"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/preview.svg" width="78" alt="预览 Lite"></a> <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases/latest/download/douyinspark.apk"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/lite_apk.svg" width="78" alt="下载 douyinspark.apk"></a> |
| <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/full.svg" width="78" alt="Pro"></a> | **抖音procc** | 包含 Lite 全部功能<br>另有精灵、媒体明细、关系变化和工具台 | <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/preview.svg" width="78" alt="预览 Pro"></a> <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/releases/latest/download/douyinpro.apk"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/full_apk.svg" width="78" alt="下载 douyinpro.apk"></a> |

Lite 不申请 INTERNET 权限。点底栏「手册」查看说明。

「补发重试」会按设置再次发送消息。想在好友回复后只补领亲密度和火星，请使用 [Pro 的精灵补领](https://github.com/tiantong007/io.github.tiantong007.douyinspark#互发消息后补领奖励pro)。

## 界面预览

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=lite&amp;page=home"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-status.png" width="230" alt="今日待发与优先处理"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=lite&amp;panel=drawer"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer.png" width="230" alt="Lite 功能菜单"></a>
  <br><sub>今日待发与优先处理 · Lite 功能菜单（点图体验）</sub>
</p>

点上方截图可预览 Lite，也可在网页顶部切换版本。会话和操作结果为离线示例，不会发送消息。赞赏码与 App 相同。

## 启用模块

1. 在已取得 Root 权限的 Android 9 及以上设备上安装 Lite（`douyinspark.apk`），包名 `io.github.tiantong007.douyinspark`。在 LSPosed 启用模块，作用域勾选「抖音」。
2. 强制停止抖音，重新打开并进入消息页。回模块点「今天」右上角刷新。两版的配置各自保存。同时安装时，Lite 会让出续火花任务，请启用并配置 Pro（Full）。
3. 只想试用时，先关闭「自动续火花」。点火花总数进入「会话名单」，展开会话编辑文案，或在模板页克隆到多个会话。克隆会覆盖原文案。
4. 在「设置」核对自动名单、发送时段和总开关。需要定时执行时，再设置「定时与唤醒」并检查唤醒权限。

## 核对发送结果

- **名单不全**　默认只看已确认的火花。点「同步详情」核对遗漏，到抖音加载更多会话，再点「完整刷新」。重点会话待复核时暂不自动发送。
- **今天还有待发**　「可发送」有可用文案，「缺文案」需要先补齐。固定发允许已确认无火花的会话加入待发，固定不发排除自动发送。
- **担心重复发**　手动发送前先看预览。常规自动发送会跳过今天发过的会话，手动发送和补发可能重复。补发默认关闭。
- **没有按时执行**　先看「唤醒诊断」，再查「日志与诊断 → 运行日志」。反馈问题前请遮住账号和消息内容。

## 支持作者

「使用文档 → 支持作者」可放大并保存微信赞赏码。赞赏完全自愿，不影响任何功能。

<p align="center">
  <img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/android/core-spark/src/main/res/drawable-nodpi/support_code.png" width="214" alt="微信赞赏码">
</p>

## 帮助与许可

[使用指南](https://github.com/tiantong007/io.github.tiantong007.douyinspark#快速上手) · [来源说明](NOTICE) · [许可条款](LICENSE)

本项目以 Apache-2.0 发布。感谢 [yfishyon/doumcp](https://github.com/yfishyon/doumcp) 和 [WorldMargin/SparkFlame](https://github.com/WorldMargin/SparkFlame)。

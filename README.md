# 抖音续火花cc · Lite

只用续火花可选 Lite。它提供今天、会话名单、模板、设置和使用文档，不申请 INTERNET 权限。底栏点「手册」查看说明。

[下载 Lite](https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases) · [打开网页预览](https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html) · [查看 Full](https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro) · [项目源码](https://github.com/tiantong007/io.github.tiantong007.douyinspark)

网页顶部选择 Lite。会话和操作结果为离线示例，不会发送消息。赞赏码与 App 相同。

<p align="center">
  <img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-status.png" width="230" alt="今日清单">
  <img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer.png" width="230" alt="Lite 全部功能">
</p>

## 启用模块

1. 在 Android 9 及以上的 Root 设备安装 `douyinspark.apk`，包名 `io.github.tiantong007.douyinspark`。在 LSPosed 启用模块，作用域勾选「抖音」。
2. 强制停止抖音，重新打开并进入消息页。回模块点「今天」右上角刷新。两个版本独立保存配置，同时安装时请启用并配置 Full。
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

[使用指南](https://github.com/tiantong007/io.github.tiantong007.douyinspark#快速上手) · [反馈问题](https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues) · [LICENSE](LICENSE) · [NOTICE](NOTICE)

本项目以 Apache-2.0 发布。感谢 [yfishyon/doumcp](https://github.com/yfishyon/doumcp) 和 [WorldMargin/SparkFlame](https://github.com/WorldMargin/SparkFlame)。

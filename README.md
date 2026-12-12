# 抖音续火花cc

<p align="center">
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark"><img src="https://img.shields.io/badge/源码仓库-douyinspark-181717?logo=github" alt="源码仓库"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro"><img src="https://img.shields.io/badge/另一版本-全功能版抖音procc-d73a4a" alt="另一版本"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/stargazers"><img src="https://img.shields.io/github/stars/tiantong007/io.github.tiantong007.douyinspark?style=social" alt="Star"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues"><img src="https://img.shields.io/github/issues/tiantong007/io.github.tiantong007.douyinspark" alt="Issue"></a>
</p>

## 界面预览

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-status.png" width="360" alt="状态看板"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer.png" width="360" alt="侧边栏"></a>
</p>

<p align="center"><sub>状态看板 · 侧边栏（点图进入可点原型）</sub></p>

抖音「自动续火花」LSPosed 模块 · **简版（lite，只续火花）**。给抖音判定今天还没互动的会话，自动发一条你自己写的私信，每会话每天最多一条。

> **关于本版本**：简版 **lite**（仅续火花），独立包名 `io.github.tiantong007.douyinspark`，可与全功能版同时安装；同时安装时简版会自动让位给全功能版、不重复发送。需要工具层请装全功能版（另一商店条目）。

**下载**：见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases)。

## 它能做什么

- **自动续火花**：五档分类（全部 / 已燃 / 待互动 / 待发 / 无火花）；第二行发送名单（自动发送 / 不发送）。
- **真实状态驱动**：徽章永远显示抖音真实状态（已燃 / 待发 / 待互动 / N 天后消失 / 重燃中 / 无火花），规则只决定「谁被自动续」，绝不改写真实状态。
- **可自定义规则**：续待发 / 续待重燃 / 待重燃门槛 / 火花最少天数 / 群聊续火花 / 允许发送时段 / 发送间隔 / 失败上限 / 单条超时。
- **定时唤醒**：每天到点拉起抖音，发完关掉。默认「自动」：有 root 就先直接启动界面，失败再回退抖音 provider 拉起后台进程；「仅 root」失败即报错、不回退；「仅免 root」只走 provider（需抖音「自启动」为允许）。15 分钟 JobScheduler 兜底。
- **唤醒权限自检**：设置页逐项检测精确闹钟、电池优化、本应用自启动、抖音自启动，每行可直达系统页；「测试唤醒」立即跑一次并显示走的是 root 还是免 root 通道。
- **执行与补发 / 模板 / 零联网**：任务跑完可回原应用 / 关抖音 / 留抖音，运行期静音；内置 2 个模板、支持继承与克隆；**不申请 INTERNET 权限**，头像表情由抖音进程取好推过来。

## 安装

1. 装本 APK。
2. LSPosed 里启用，勾作用域「抖音」。
3. **强制停止抖音再打开**。
4. 打开模块 App 一次，看「设置 → 运行日志」有内容即接通。
5. 设置 → 定时唤醒 → 唤醒权限：确认「精确闹钟 / 电池不限制 / 本应用自启动 / 抖音自启动」四项都开启，点「测试唤醒」提示「已拉起抖音」即通。

## 致谢

- [yfishyon/doumcp](https://github.com/yfishyon/doumcp)：本项目的部分抖音 IM 协议与表情交互参考了该项目的公开实现（Apache-2.0）。本项目与 doumcp 无隶属关系。
- [WorldMargin/SparkFlame](https://github.com/WorldMargin/SparkFlame)：本项目 v1.5.x 阶段基于该项目（Apache-2.0）二次开发，后续调度与注入层已重写。感谢其早期工作。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

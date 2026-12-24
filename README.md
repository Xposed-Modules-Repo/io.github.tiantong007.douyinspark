# 抖音续火花cc

<p align="center">
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark"><img src="https://img.shields.io/badge/源码仓库-douyinspark-181717?logo=github" alt="源码仓库"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro"><img src="https://img.shields.io/badge/另一版本-全功能版抖音procc-d73a4a" alt="另一版本"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/stargazers"><img src="https://img.shields.io/github/stars/tiantong007/io.github.tiantong007.douyinspark?style=social" alt="Star"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues"><img src="https://img.shields.io/github/issues/tiantong007/io.github.tiantong007.douyinspark" alt="Issue"></a>
</p>

## 界面预览

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-status.png" width="300" alt="状态看板"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer.png" width="300" alt="侧边栏"></a>
</p>

<p align="center"><sub>状态看板 · 侧边栏（点图进入可点原型）</sub></p>

抖音「自动续火花」LSPosed 模块 · **简版（lite，只续火花）**：给抖音判定今天还没互动的会话，自动发一条你自己写的私信，每会话每天最多一条。

> **关于本版**：简版 **lite**（仅续火花），独立包名 `io.github.tiantong007.douyinspark`，不申请 INTERNET 权限；可与全功能版同时安装，同时安装时简版自动让位、不重复发送。需要 81 个工具 / MCP 接口请装全功能版（另一商店条目）。

**下载**：见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark/releases)。

## 安装

1. 装本 APK，LSPosed 里启用并勾作用域「抖音」。
2. 强制停止抖音再打开；打开模块 App 一次，看「续火花设置 → 运行日志」有内容即接通。
3. 续火花设置 → 打开「自动续火花」→「唤醒权限」四项（精确闹钟 / 电池不限制 / 本应用自启动 / 抖音自启动）全部开启 →「测试唤醒」提示已拉起抖音即通。

## 怎么用

- **看板**：`全部 / 已燃 / 待互动 / 待发 / 无火花` 和 `自动发送 / 不发送` 只是筛选；徽章是抖音真实状态（已燃 / 待发 / 待互动 / N 天后消失 / 重燃中 / 无火花）；名字下 `规则 / 固定发 / 固定不发` 是发送判定，红色 `未配文案` 表示没写文案不会发。点某一行进会话编辑写文案或改固定发；行尾开关是勾选手动发送。
- **配文案（模板）**：内置 2 个模板可「用这个建模板」，我的模板可编辑 / 克隆 / 删除；每条会话必须写脚本或挂宏才会发，只改模板正文不算。
- **规则（续火花设置 → 续火花规则）**：选谁被自动续（待发 / 待重燃 / 门槛 / 最少天数 / 群聊 / 发送时段 / 间隔 / 失败上限 / 单条超时），默认有火花全续，可恢复默认；规则只决定发不发，不改徽章。设置页顶部「自动续火花」是总开关。
- **定时唤醒（续火花设置 → 续火花）**：打开「定时唤醒」，设唤醒时间和启动方式（自动 / 仅 root / 仅免 root），保持「调度兜底」开启。
- **手动发 / 补发**：勾选会话 → 右下角「立即发送 N 个」→ 确认（不受自动名单限制）。续火花设置里可开「补发重试」和「任务收尾与运行」。
- **确认成功**：续火花设置 → 运行日志看每轮发了谁、跳过谁、失败原因；自动发送每会话每天最多一条。

## 致谢与许可

- [yfishyon/doumcp](https://github.com/yfishyon/doumcp)：部分抖音 IM 协议与表情交互参考了该项目的公开实现（Apache-2.0）。本项目与 doumcp 无隶属关系。
- [WorldMargin/SparkFlame](https://github.com/WorldMargin/SparkFlame)：本项目 v1.5.x 阶段基于该项目（Apache-2.0）二次开发，后续调度与注入层已重写。

Apache-2.0，见 [LICENSE](LICENSE)。

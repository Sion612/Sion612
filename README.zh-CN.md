# Sion612

[English](https://github.com/Sion612/Sion612)

我做了两个浏览器工具，一个帮学生对照原始要求检查作业，一个把额度重置提示换算成当地时间。我也会给不同的编程智能体布置同一道题，记录它们交付的结果，比较不同指令和技能带来的影响。

## 直接试用

**[RubricTrail](https://sion612.github.io/rubrictrail/)** · [源码](https://github.com/Sion612/rubrictrail)

把草稿和作业要求逐项对照，回到原文检查依据，再把勾选和笔记保存到本地。想先看效果，可以直接点 **开始检查 → 填入示例 → 核对要求**，全程不用上传文件。

**[WhenReset](https://sion612.github.io/whenreset/)** · [手动换算](https://sion612.github.io/whenreset/offline/) · [下载预览版](https://github.com/Sion612/whenreset/releases/tag/v0.2.0-preview.5) · [源码](https://github.com/Sion612/whenreset)

粘贴 `Resets in 2h 15m`，切换时区，就能看到同一时刻在两个地区分别是几点。下载离线版后，断网也能使用。

## 实验记录

| 想回答的问题 | 可以查阅的材料 |
| --- | --- |
| 20 分钟内，编程智能体能修好截止日期，还能说清楚验证了什么吗？ | [查看首轮实验结果](https://github.com/Sion612/agentic-coding-benchmark/blob/main/results/004-maintenance/README.zh-CN.md) · [全部任务](https://github.com/Sion612/agentic-coding-benchmark) |
| 先不看模型名，你会选哪只骑自行车的鹈鹕？ | [随机看图，原位揭晓](https://sion612.github.io/pelican-svg-benchmark/#shuffle) · [10 份原始 SVG 和生成记录](https://github.com/Sion612/pelican-svg-benchmark) |

## 部分已合并的开源贡献

- [jsii-rosetta #3966](https://github.com/aws/jsii-rosetta/pull/3966) 支持读取含接口成员文档覆盖的程序集。[projen #5094](https://github.com/projen/projen/pull/5094) 修复了改写继承选项的说明后，工具会误报选项重复的问题。
- [Editor.js #3033](https://github.com/codex-team/editor.js/pull/3033) 将保存失败传递给调用方，方便应用处理错误。
- [unplugin #642](https://github.com/unjs/unplugin/pull/642) 说明 Vite 开发模式和 webpack 监听模式下 `buildEnd` 的触发时机。

[查看其他已合并的上游贡献](https://github.com/pulls?q=is%3Apr+author%3ASion612+is%3Amerged+-user%3ASion612)

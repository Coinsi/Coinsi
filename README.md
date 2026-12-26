# 你好，我是 Coinisi 👋

我做全栈开发，也喜欢把故事拍成短片。最近在做两个 AI Agent，一个陪我剪片子，一个帮我改代码。

## [Inspiration](https://github.com/Coinsi/inspiration) · AI 视频创作

<a href="https://coinisi.com/?study=train&amp;shot=2">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/letter-mobile.webp">
    <img src="assets/letter.webp" width="100%" alt="《没有寄出的信》的三个镜头。她走过书店，坐上夜车，清晨独自站在渡口。点击试剪。">
  </picture>
</a>

**[试剪《没有寄出的信》](https://coinisi.com/?study=train&shot=2)**　把「天亮后，我在渡口等你」改成「不用来接我了」，再看最后一镜。

这支 14 秒的短片只用了三张图。你也可以导入一章小说，让创作助手改编剧本、画分镜，等你看过再生成视频，最后在时间线上剪成片。

[源码](https://github.com/Coinsi/inspiration) · [创作流程](https://github.com/Coinsi/inspiration/blob/main/docs/architecture/agent-harness/STORY_TO_FILM.md) · [MCP 与命令行](https://coinisi.com/for-agents)

## [CodeAgent](https://github.com/Coinsi/code-agent) · 本地编程助手

我用 OpenAI Codex 的 Rust 内核做了一款编程助手，在桌面、浏览器、终端和 VS Code 里都能用。可以接入模型服务，也可以用 llama.cpp 在本机运行模型。

修 bug 时，先限定它能改的文件，确认代码差异，再运行测试。下次打开原会话就能接着做。

<details>
<summary>查看工作台 · 修复空列表的结算结果</summary>

![示例项目中，工作台拦截了范围外的编辑，右侧显示 calc.py 新增的两行代码。](assets/codeagent.png)

</details>

[源码](https://github.com/Coinsi/code-agent) · [下载预览版](https://github.com/Coinsi/code-agent/releases/tag/v0.1.0-dev.1) · [上手示例](https://github.com/Coinsi/code-agent/blob/main/docs/quickstart.md#第一次修复和恢复) · [内核接入设计](https://github.com/Coinsi/code-agent/blob/main/docs/adr/001-engine-adapter.md)

---

[个人博客](https://www.coinisi.love/) · [Bilibili](https://space.bilibili.com/669002132) · [CSDN](https://blog.csdn.net/weixin_64054026) · [微信公众号](https://mp.weixin.qq.com/s/NfkT7BvdkNDLCcbmyl0AMg)

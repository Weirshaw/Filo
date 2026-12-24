**[Filo 官网](https://weirshaw.github.io/Filo/)**　·　**简体中文**　·　[English](README.en.md)

![Filo · 离开电脑，也能接着聊。右侧是准备影展开场短片的手机离线示例。](assets/filo-zh.png)

**用 Filo，在安卓手机上接着聊电脑里的 Codex 和 Google Antigravity 对话。** 项目继续在 Windows 上运行。你可以在路上看回复、补一句要求，把想细看的结果留到电脑。

[先看离线示例](docs/zh-CN/demo.md)　·　[第一次连接](docs/zh-CN/start.md)　·　[出门前设置](docs/zh-CN/remote.md)

> **2.0.0-rc.25 仅供本机内测，尚未开放下载。** 这里提供使用文档。GitHub 自动生成的 Source code 压缩包只含仓库资料。[安装与更新](docs/zh-CN/download.md)

## 先让手机看见一条对话

准备一部 Android 11 及以上的 ARM64 手机、一台 Windows 10/11 x64 电脑，以及电脑上已登录的任一智能体。两端接入同一个可信网络即可。

1. **电脑**　完整解压，打开 `Pocket.exe`。确认 Filo 识别到 Codex，或在「智能体」选一条 Antigravity 对话，点「只读共享」。
2. **电脑**　选「同一网络 → 连接手机」。勾选智能体，选「指定对话」并完成选择。想先只看，取消续聊和审批，其他权限保持关闭。核对后生成二维码。
3. **手机**　打开 Filo，点「扫码连接」。两端 8 位指纹大小写完全相同才确认。找到同一个项目、同一个标题和同一句最新回复，就连好了。

<a href="assets/pair-result.png"><img src="assets/pair-result.png" width="405" alt="安卓手机的 Codex 列表里只有「沿岸影展」的一条对话，右下角显示「只读」。"></a>

*示意数据。手机上显示「只读」时，可以写草稿，等电脑授权后再手动发送。*

## 手机上能做什么

| 想做的事 | Codex | Google Antigravity |
| --- | --- | --- |
| 看原对话 | 按授权范围打开 | 先在电脑选好要共享的对话 |
| 补一句话 | 打开续聊权限 | 启用「Pocket 连接」并允许共享和设备续聊 |
| 处理请求 | 逐条核对 Filo 接到的部分命令或文件修改 | 回到电脑处理 |
| 看成果 | 读文字，获准后可预览支持的图片或另存文件 | 读文字，文件在电脑上看 |

比如，你在路上想起「保留海浪声，片名再晚一秒」。在原对话发一次就好。要在大屏看成片，点「… → 留到电脑 → 看效果」，回到 Windows 的「从手机接着做」找回它。

项目和登录状态由电脑上的智能体管理。手机会收到已共享的内容。真实操作可能修改文件，也会沿用原服务的计费规则。出门使用还需要 Tailscale，电脑要保持唤醒并运行 Filo。

[新建、模型和权限](docs/zh-CN/agents.md)　·　[数据与撤权](docs/zh-CN/privacy.md)　·　[排查问题](docs/zh-CN/help.md)　·　[安全反馈](SECURITY.md)

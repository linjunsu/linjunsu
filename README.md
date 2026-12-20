[![linjunsu · ljs-dev · 四款编程助手，一套中文开发规范](art/ljs-dev.svg)](https://github.com/linjunsu/ljs-dev)

我把开发习惯写进了 [**ljs-dev**](https://github.com/linjunsu/ljs-dev)。改个按钮，当前助手自己验。要查退款会不会重复入账，就请另一个助手找反例。

**[安装 ljs-dev →](https://github.com/linjunsu/ljs-dev#安装与更新)**　 · 　[需求示例](https://github.com/linjunsu/ljs-dev#从一条需求开始)　 · 　[多模型协作](https://github.com/linjunsu/ljs-dev#一个终端里协作)　 · 　[技能目录](https://github.com/linjunsu/ljs-dev/tree/main/skills)

[![Token Lite · 在 Windows 11 任务栏和 macOS 菜单栏查看 AI 用量与剩余额度](art/token-lite.svg)](https://github.com/linjunsu/token-lite)

**[下载 Token Lite →](https://github.com/linjunsu/token-lite/releases/latest)**　 · 　[安装说明](https://github.com/linjunsu/token-lite#快速开始)　 · 　[支持的 5 款工具](https://github.com/linjunsu/token-lite#支持的-ai-工具)　 · 　[任务栏与贴边小条](https://github.com/linjunsu/token-lite#界面预览)

<details>
  <summary>查看用量趋势与额度面板</summary>
  <p>Token Lite 在本地汇总 Claude Code、Codex、Antigravity、DSH 和 ZCode 的用量。前三款还能查剩余额度和重置时间。</p>
  <p><a href="https://github.com/linjunsu/token-lite/blob/main/docs/images/hero-overview.png"><img src="https://raw.githubusercontent.com/linjunsu/token-lite/main/docs/images/hero-overview.png" width="100%" alt="Token Lite 公开预览，含今日用量、剩余额度、近 30 天趋势和各工具用量"></a></p>
</details>

## 我的三个终端工具

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/claude-code-kit"><img src="art/kit.svg" width="100%" alt="Claude Code 状态栏和子任务面板"></a>
      <h3><a href="https://github.com/linjunsu/claude-code-kit">Claude Code 配置手册</a></h3>
      <p>状态栏看用量，子任务看进度。长对话压缩后，带着原来的要求继续做。</p>
      <a href="https://github.com/linjunsu/claude-code-kit#按需挑一项">四项配置</a> · <a href="https://github.com/linjunsu/claude-code-kit/blob/main/04_压缩插件配置.md">压缩续做</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/agy-progress"><img src="art/progress.svg" width="100%" alt="Antigravity 在工具调用之间汇报进度"></a>
      <h3><a href="https://github.com/linjunsu/agy-progress">Antigravity 边做边报</a></h3>
      <p>连续跑了好几轮工具还没说话？提醒它用一句话报个进展，接着干。</p>
      <a href="https://github.com/linjunsu/agy-progress/blob/main/配置说明.md">配置步骤</a> · <a href="https://github.com/linjunsu/agy-progress/blob/main/配置说明.md#可调阈值">调整频率</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/claude-code-toast"><img src="art/toast.svg" width="100%" alt="点击 Windows 通知跳回终端"></a>
      <h3><a href="https://github.com/linjunsu/claude-code-toast">Claude Code 终端通知</a></h3>
      <p>等我确认时，点一下 Windows 通知，直接回到 Warp 标签页或 Pebrel 分屏。</p>
      <a href="https://github.com/linjunsu/claude-code-toast#行为">通知规则</a> · <a href="https://github.com/linjunsu/claude-code-toast#手动安装">安装步骤</a>
    </td>
  </tr>
</table>

## DeepSeek 调用笔记

<img src="art/spec.svg" width="26" align="absmiddle" alt="">　[**DeepSeek V4 调用规格**](https://github.com/linjunsu/dsh-peak-call)　给开发者一份请求指南，给程序一份 [JSON 字段定义](https://github.com/linjunsu/dsh-peak-call/blob/main/minimal-surface.json)。

<img src="art/relay.svg" width="26" align="absmiddle" alt="">　[**DeepSeek 中转检查**](https://github.com/linjunsu/dsh-relay-check)　并排比较多个接口的响应，判断模型是否可能降级。[演示模式说明](https://github.com/linjunsu/dsh-relay-check#网页界面)

<p align="center">
  <a href="https://github.com/linjunsu/token-lite/blob/main/src/limits.rs"><img src="art/rust.svg" alt="Rust · 剩余额度" title="看 Token Lite 怎么查额度" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/claude-code-toast/blob/main/focus.ps1"><img src="art/ps.svg" alt="PowerShell · 终端窗口定位" title="看我怎么找回终端窗口" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/dsh-relay-check/blob/main/src/protocols.mjs"><img src="art/js.svg" alt="JavaScript · 三种 API 协议" title="看三种 API 协议怎么接" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/claude-code-kit/blob/main/源文件/local-mods/self-compact/hooks/register.ts"><img src="art/ts.svg" alt="TypeScript · 上下文压缩" title="看压缩后怎么继续任务" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/agy-progress/blob/main/源文件/hooks/silent_turn_nudge.py"><img src="art/py.svg" alt="Python · 静默进度提醒" title="看静默提醒的触发条件" height="32"></a>
</p>

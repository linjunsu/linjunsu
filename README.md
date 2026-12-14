![linjunsu · AI 编程工具与终端配置](lakeside.svg)

<p align="center">
  <a href="https://github.com/linjunsu/claude-code-toast/blob/main/focus.ps1"><img src="art/ps.svg" alt="PowerShell · 终端窗口定位" title="看我怎么找回终端窗口" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/dsh-relay-check/blob/main/src/protocols.mjs"><img src="art/js.svg" alt="JavaScript · 三种 API 协议" title="看三种 API 协议怎么接" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/claude-code-kit/blob/main/源文件/local-mods/self-compact/hooks/register.ts"><img src="art/ts.svg" alt="TypeScript · 上下文压缩" title="看压缩后怎么继续任务" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/agy-progress/blob/main/源文件/hooks/silent_turn_nudge.py"><img src="art/py.svg" alt="Python · 静默进度提醒" title="看静默提醒的触发条件" height="32"></a>
</p>

## AI 在干活，还是卡住了？

不想隔几分钟就问一句「做完没」，我给常用的两个编程助手都加了进度提示。

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/linjunsu/claude-code-kit"><img src="https://raw.githubusercontent.com/linjunsu/claude-code-kit/main/preview.svg" alt="Claude Code 状态栏和两个子任务的显示示意" width="100%"></a>
      <h3><a href="https://github.com/linjunsu/claude-code-kit">Claude Code 配置手册</a></h3>
      <p>看每个子任务在忙什么、上下文用了多少。长对话压缩后，还能带着最初的要求接着做。</p>
      <a href="https://github.com/linjunsu/claude-code-kit/blob/main/01_状态栏显示配置.md">状态栏</a> · <a href="https://github.com/linjunsu/claude-code-kit/blob/main/02_子agent插件配置.md">子任务行</a> · <a href="https://github.com/linjunsu/claude-code-kit/blob/main/03_EasyRead回复模式配置.md">EasyRead</a> · <a href="https://github.com/linjunsu/claude-code-kit/blob/main/04_压缩插件配置.md">压缩续做</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/linjunsu/agy-progress"><img src="https://raw.githubusercontent.com/linjunsu/agy-progress/main/preview.svg" alt="Antigravity 在工具调用之间简短汇报进度的示意" width="100%"></a>
      <h3><a href="https://github.com/linjunsu/agy-progress">Antigravity 边做边报</a></h3>
      <p>工具跑了好几轮，聊天框还没动静？下次调用模型时，提醒它说一句进展，接着干。</p>
      <a href="https://github.com/linjunsu/agy-progress/blob/main/配置说明.md">配置步骤</a> · <a href="https://github.com/linjunsu/agy-progress/blob/main/源文件/规则片段_边做边报.md">中文规则</a> · <a href="https://github.com/linjunsu/agy-progress/blob/main/配置说明.md#可调阈值">调整提醒频率</a>
    </td>
  </tr>
</table>

## 我的终端工具

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/linjunsu/ljs-dev"><img src="art/rules.svg" width="110" align="right" alt="共用验收清单"><strong>ljs-dev</strong></a>
      <p>四款编程助手共用一套中文开发规范。换个工具，不用重讲一遍。</p>
      <a href="https://github.com/linjunsu/ljs-dev#从一条需求开始">看需求示例</a> · <a href="https://github.com/linjunsu/ljs-dev#安装与更新">安装</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/linjunsu/claude-code-toast"><img src="art/toast.svg" width="110" align="right" alt="Windows 通知"><strong>claude-code-toast</strong></a>
      <p>等我确认时，点一下 Windows 通知就能回到对应的终端窗口。</p>
      <a href="https://github.com/linjunsu/claude-code-toast#行为">通知规则</a> · <a href="https://github.com/linjunsu/claude-code-toast#手动安装">安装</a>
    </td>
  </tr>
</table>

## DeepSeek 调用笔记

<img src="art/spec.svg" width="26" align="absmiddle" alt="">　[**DeepSeek V4 调用规格**](https://github.com/linjunsu/dsh-peak-call)　给开发者一份请求指南，给程序一份 [JSON 字段定义](https://github.com/linjunsu/dsh-peak-call/blob/main/minimal-surface.json)。

<img src="art/relay.svg" width="26" align="absmiddle" alt="">　[**DeepSeek 中转检查**](https://github.com/linjunsu/dsh-relay-check)　并排比较多个接口的响应，判断模型是否可能降级。[演示模式说明](https://github.com/linjunsu/dsh-relay-check#网页界面)

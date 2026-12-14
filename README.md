![linjunsu · AI 开发工具与数据应用](lakeside.svg)

<p align="center">
  <a href="https://github.com/linjunsu/claude-code-toast/blob/main/focus.ps1"><img src="art/ps.svg" alt="PowerShell · 终端窗口定位" title="看我怎么找回终端窗口" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/dsh-relay-check/blob/main/src/protocols.mjs"><img src="art/js.svg" alt="JavaScript · 三种 API 协议" title="看三种 API 协议怎么接" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/ai-stock-analysis-panel/blob/main/src/lib/analysis.ts"><img src="art/ts.svg" alt="TypeScript · 行情分析" title="看行情分析的实现" height="32"></a>&nbsp;
  <a href="https://github.com/linjunsu/mining-daily-report/blob/main/agent/workflow.py"><img src="art/py.svg" alt="Python · 矿业日报工作流" title="看日报生成流程" height="32"></a>
</p>

## 我怎么和 AI 一起写代码

我喜欢在一个终端里说清需求，让助手分头干活。轮到我做决定时，点一下通知就能回来。

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/ljs-dev"><img src="art/rules.svg" width="100%" alt="四个助手共用一张验收清单"></a>
      <h3><a href="https://github.com/linjunsu/ljs-dev">ljs-dev</a></h3>
      <p>四款助手共用一套中文开发规范，换工具也能沿用同一套验收标准。</p>
      <a href="https://github.com/linjunsu/ljs-dev#从一条需求开始">看需求示例</a> · <a href="https://github.com/linjunsu/ljs-dev#安装与更新">安装</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/cc-plugin-codex"><img src="art/pair.svg" width="100%" alt="Codex 验收 Claude Code 的实现"></a>
      <h3><a href="https://github.com/linjunsu/cc-plugin-codex">cc-plugin-codex</a></h3>
      <p>Codex 拆任务，Claude Code 写代码，再由 Codex 检查改动、跑测试。</p>
      <a href="https://github.com/linjunsu/cc-plugin-codex/blob/main/README.zh-CN.md#快速开始">中文上手指南</a> · <a href="https://github.com/linjunsu/cc-plugin-codex/blob/main/README.zh-CN.md#工具日志">日志</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/linjunsu/claude-code-toast"><img src="art/toast.svg" width="100%" alt="点击通知跳回原来的终端分屏"></a>
      <h3><a href="https://github.com/linjunsu/claude-code-toast">claude-code-toast</a></h3>
      <p>点一下 Windows 通知，直接回到 Warp 标签页或 Pebrel 分屏。</p>
      <a href="https://github.com/linjunsu/claude-code-toast#行为">通知规则</a> · <a href="https://github.com/linjunsu/claude-code-toast#手动安装">安装</a>
    </td>
  </tr>
</table>

## 模型调用与数据应用

<img src="art/spec.svg" width="26" align="absmiddle" alt="">　[**DeepSeek V4 调用规格**](https://github.com/linjunsu/dsh-peak-call)　给开发者一份请求指南，给程序一份 [JSON 字段定义](https://github.com/linjunsu/dsh-peak-call/blob/main/minimal-surface.json)。

<img src="art/relay.svg" width="26" align="absmiddle" alt="">　[**DeepSeek 中转检查**](https://github.com/linjunsu/dsh-relay-check)　并排比较多个接口的响应，判断模型是否可能降级。[演示模式说明](https://github.com/linjunsu/dsh-relay-check#网页界面)

<img src="art/stock.svg" width="26" align="absmiddle" alt="">　[**股票分析面板**](https://github.com/linjunsu/ai-stock-analysis-panel)　把 Tushare 行情、价格走势和历次 AI 分析放在[同一个面板](https://github.com/linjunsu/ai-stock-analysis-panel#项目预览)。

<img src="art/ore.svg" width="26" align="absmiddle" alt="">　[**矿业日报**](https://github.com/linjunsu/mining-daily-report)　用三个 MCP 服务汇总新闻、矿产报告和价格。[读一份锂矿简报](https://github.com/linjunsu/mining-daily-report/blob/main/examples/pilbara-report.md)（模拟数据）

<details>
  <summary>预览中转检查工具与股票分析面板（演示数据）</summary>
  <p align="center">
    <a href="https://github.com/linjunsu/dsh-relay-check/blob/main/docs/screenshot.png"><img src="https://raw.githubusercontent.com/linjunsu/dsh-relay-check/main/docs/screenshot.png" width="33%" align="top" alt="DeepSeek 中转检查工具，演示数据"></a>
    <a href="https://github.com/linjunsu/ai-stock-analysis-panel/blob/main/docs/assets/ai-stock-analysis-panel.png"><img src="https://raw.githubusercontent.com/linjunsu/ai-stock-analysis-panel/main/docs/assets/ai-stock-analysis-panel.png" width="62%" align="top" alt="股票分析面板，行情与历史记录"></a>
  </p>
</details>

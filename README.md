<p align="center"><img src="sigma-icon.png" width="96" alt="Six Sigma Review"></p>

# Six Sigma Review and Quality Analysis
## 六西格玛纠错与质量分析

**12 件不良，15 处缺陷。算 DPU 该用哪个数？**

核对六西格玛习题和答案，复算质量指标，检查 FMEA 评分依据，规划下一步现场验证。可以直接输入问题，也可以上传你有权使用的题目、表格或答案页。

**12 defective units, 15 defects. Which count belongs in DPU?**

Check Six Sigma exercises against the source, recalculate quality metrics, review FMEA ratings and plan a shop-floor investigation. Start with a question or attach an exercise, table or answer key you have permission to share.

## 一句话安装 · Install from GitHub

把下面这句话发给支持从 GitHub 安装技能的 AI 客户端。无需手动下载或解压。

```text
请帮我从 https://github.com/ras788997-ship-it/six-sigma-expert 安装 six-sigma-expert 技能，安装后确认能识别它。
```

For AI clients that support GitHub skill installation, paste this message into the chat.

```text
Please install the six-sigma-expert skill from https://github.com/ras788997-ship-it/six-sigma-expert and verify that it is discoverable.
```

**Codex** 可直接给出 [技能目录](https://github.com/ras788997-ship-it/six-sigma-expert/tree/main/skills/six-sigma-expert)。如果安装器要求指定路径，使用 `skills/six-sigma-expert`。

```text
请用 $skill-installer 安装 https://github.com/ras788997-ship-it/six-sigma-expert/tree/main/skills/six-sigma-expert
```

**终端 · Terminal**　使用 [Skills CLI](https://skills.sh/docs/cli) 时，只要提供仓库名，按提示选择客户端即可。With the Skills CLI, use the repository name and select your agent.

```sh
npx skills add ras788997-ship-it/six-sigma-expert
```

安装后新开对话，试试下方问题。如果已有同名的自用版，请保留原配置。仅支持文件导入的客户端可使用 [备用安装包](https://github.com/ras788997-ship-it/six-sigma-expert/releases/tag/v0.4.0)。

Start a new chat and try the example below. Keep any existing custom installation. Clients that only accept file imports can use the [release packages](https://github.com/ras788997-ship-it/six-sigma-expert/releases/tag/v0.4.0).

**轻量版 · Lite edition**  
分析由你正在使用的 AI 客户端完成，无需另外配置密钥。技能目录只含简要任务说明和必要的展示信息，不包含作者的详细审核规则、开发脚本或原始资料库。效果取决于客户端模型和可读取的材料。

Your AI client performs the analysis. No additional API key is required. The skill directory contains short task instructions and display metadata. The author’s detailed review rules, development tools and source library remain private. Results depend on the model and accessible documents.

## 试一试 · Try it

> 抽检 240 件，有 12 件不良，共发现 15 处缺陷。答案说 DPU 是 5%，对吗？请分别复算不良品率和 DPU。
>
> We inspected 240 units. Twelve were defective, with 15 defects in total. The answer key reports DPU as 5%. Is that correct? Calculate both metrics.

| 指标 · Metric | 计算 · Calculation |
| --- | --- |
| 不良品率 · Fraction defective | 12 / 240 = **5%** |
| 每单位缺陷数 · Defects per unit (DPU) | 15 / 240 = **0.0625** |

一件产品可能有多处缺陷。要核对答案原文，请同时提供题目和答案页，要求标出页码、题号或表格位置。没有原文时只能核算数字。

A unit can have several defects. For a source check, attach the question and answer pages and ask for the page, question number or cell. With only the numbers, the skill can verify the arithmetic.

## 更多用法 · More examples

- 只调整焊接电流，能降低 FMEA 探测度评分吗？还缺哪些验证记录？  
  Does changing welding current justify a lower FMEA detection rating? What evidence is missing?
- 换料后不良率升高了，夜班抽样占比也变了。下一步该怎么验证？  
  The fraction defective rose after a material change, and the night shift’s share of the sample changed too. What should we check next?

仅使用你有权分享的资料。请先去除个人信息与企业机密。  
Only share material you are authorized to use. Remove personal and confidential information first.

## 使用范围 · Usage

允许下载、安装和使用。未经作者许可，请勿重新分发、改编或转售安装包。本项目不提供开源许可。

You may download, install and use the skill. Please obtain permission before redistributing, modifying or reselling the packages. No open-source license is granted.

© 2026 ras788997-ship-it. All rights reserved.

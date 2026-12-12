## AlphaGBM · Open-source investment research tools

We build skills that help AI agents show their sources, weigh conflicting evidence, and flag what still needs checking.

我们开发开源投研工具，帮助你追溯 AI 的判断依据、对照正反证据，找出需要核实的问题。

[Website · 官网](https://www.alphagbm.com/skills)　·　[Installation](https://github.com/AlphaGBM/skills/blob/main/docs/INSTALLATION.md)　·　[中文指南](https://github.com/AlphaGBM/skills/blob/main/docs/README.zh.md)　·　[Q&A · 社区问答](https://github.com/AlphaGBM/skills/discussions/categories/q-a)

### Choose a project · 按任务选项目

| Project · 项目 | What do you want to do? · 你想做什么？ |
| --- | --- |
| **[Skills](https://github.com/AlphaGBM/skills)** | Research a stock or compare options strategies.<br>分析个股，比较期权策略。 |
| **[Investment Masters](https://github.com/AlphaGBM/investment-masters)** | Compare how Buffett and Howard Marks might assess the same thesis.<br>从 15 种投资方法中选两种，例如用巴菲特和马克斯的视角检验同一观点。 |
| **[Trading Skills](https://github.com/AlphaGBM/alphagbm-trading-skills)** | Investigate a price move after earnings or review a past decision.<br>分析财报后的股价波动，复盘当时的交易判断。 |

### Try an example · 看一个样例

**[View sample stock research (JSON) · 查看个股研究样例](https://github.com/AlphaGBM/skills/blob/main/demo/stock-opportunities.json)**

The sample shows positive momentum, but the valuation needs a fresh look. Compare `supporting` with `opposing`, then check `nextCheckpoints` to see what to verify next.

样例中，股价动量偏强，估值仍待核实。先对照支持与反对证据，再看核查清单，例如公司最新的业绩指引是否有变化。

*This example uses synthetic data and requires no account. [Access and usage limits](https://github.com/AlphaGBM/skills/blob/main/docs/ACCESS.md) apply to account-based research.*  
*样例使用模拟数据，无需账号。调用在线研究服务前，请查看权限与用量限制。*

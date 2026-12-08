# CDNOW 用户价值分层与召回策略

基于公开 CDNOW 历史交易数据，结合购买频次、末购间隔、历史消费和预测价值，回答“有限运营资源应该优先覆盖哪些用户”。

**技术栈：Python · Pandas · PyMC-Marketing · BG/NBD · Gamma-Gamma · Jupyter**

## 结果概览

| 指标 | 结果 |
|---|---:|
| 用户数 / 交易记录数 | 2,357 / 6,919 |
| 已复购且超过 90 天未购的用户 | 852 |
| 上述用户贡献的历史消费占比 | 47.84% |
| 26 周留出验证：历史频率基线 MAE | 0.584 |
| 26 周留出验证：BG/NBD MAE | 0.502 |
| 购买次数 MAE 相对下降 | 约 14% |

BG/NBD 预测购买频次与购买概率，Gamma-Gamma 预测购买金额，二者结合估计未来价值。14% 对应 BG/NBD 购买次数预测相对历史频率基线的改善。

## 查看分析

- [完整分析 Notebook：背景、口径、模型验证、分层与召回实验方案](用户购买行为分析.ipynb)
- [用户运营分层明细](运营分析结果/用户运营分层明细.csv)
- [运营分层汇总](运营分析结果/运营分层汇总.csv)

Notebook 已保留主要计算输出和图表，可以直接在 GitHub 查看，无需运行 MCMC。

## 分层与运营建议

重点讨论三个群体：高预期价值维护 247 人、历史高消费召回 257 人、首购后未复购 1,205 人。同时保留久未购低成本触达 595 人、常规复购维护 53 人；近期首购培育规则在当前数据中没有样本。

召回方案优先设计低频提醒实验，比较触达组与保留组的购买差异。预测值用于排序参考；当前没有实际营销投放或增量收益结论。

## 本地运行

当前依赖快照来自 Windows / Python 3.14。建议使用独立环境；其他 Python 版本需检查依赖兼容性。

```bash
python -m venv .venv
# Windows PowerShell
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe -m jupyterlab
```

macOS/Linux 使用 `.venv/bin/python`。在仓库根目录启动 Jupyter，打开 Notebook 并按顺序执行。首个数据单元格需要联网；完整运行包括 MCMC，耗时取决于机器。末尾导出单元格会更新仓库内 `运营分析结果/` 下的同名 CSV。

## 数据来源与边界

数据读取自 [PyMC-Marketing 的 CDNOW 示例交易数据](https://github.com/pymc-labs/pymc-marketing/blob/main/data/cdnow_transactions.csv)，观察期为 1997-01-01 至 1998-06-30。来源链接指向上游 main 分支；源数据更新可能影响复现结果。

购买次数采用周聚合模型口径，同一周多笔交易会合并。金额模型验证期总消费预测高估 7.55%；未来 12 个月 CLV 没有对应的 12 个月留出验证。MCMC 未固定随机种子，重新运行的后验估计可能略有差异。随附 CSV 为已保存的计算快照，策略文案以 Notebook 当前方案为准。

这是公开数据上的个人分析项目，运营建议和实验设计尚未实施。

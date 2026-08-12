# plan-research-story

用于把研究想法、项目总结和阶段性结果组织成可辩护的论文故事，包括创新定位、相关文献边界、目标期刊梯队、Results 结构、图表逻辑和决定性实验方案。

本 Skill 支持持续维护 `paper_plan/experiment_plan.md`：当研究者补充、修正、撤回或更新项目信息时，它会更新同一份 Results/实验计划，并同步调整主张、实验组、数据划分、评价指标、图表、优先级和转向规则。

## 安装

将下面这句话直接发送给 Codex：

> 请使用 `$skill-installer` 安装这个 Skill：  
> https://github.com/yuanweibin/plan-research-story-skill/tree/main/skills/plan-research-story

安装完成后，在下一轮任务中即可使用。如果没有立即出现在 Skill 列表中，请重启 Codex。

## 使用

### 梳理论文故事

> 使用 `$plan-research-story` 帮我梳理研究的核心问题、论文主线、创新边界和期刊定位。

### 设计 Results 与实验方案

> 使用 `$plan-research-story` 根据我的贡献和初步结果，生成详细的 Results 与实验设计方案。

Skill 会按需创建：

```text
paper_plan/
├── story_brief.md
├── paper_outline.md
├── evidence_audit.md
└── experiment_plan.md
```

其中 `evidence_audit.md` 只用于明确的证据审查，`experiment_plan.md` 用于明确的实验规划或已经启动的持续实验计划。

### 持续更新实验计划

在已有 `paper_plan/experiment_plan.md` 的项目中，可以继续提供信息：

> 更正：200 个高精度样本是全部数据，而不是训练集；测试采用五折交叉验证。

> 新结果：Transolver 在未见几何测试集上的 Relative L2 降低了 12%，共运行 5 个随机种子。

> 由于计算预算限制，暂时无法增加新的高精度仿真。

Skill 将读取并更新现有计划，而不是生成互相冲突的版本。

## 核心能力

- 将项目组织为科学问题、论文主张、证据和读者 takeaway；
- 提供 evidence-first、higher-upside 和 fallback 等不同叙事；
- 聚焦检索最接近的文献并界定暂定创新边界；
- 推荐 current-fit、stretch 和 fallback 期刊梯队；
- 按科学问题而非工作 chronology 设计 Results；
- 用详细表格规划实验组、对照组、变量、指标、成功标准和失败分支；
- 区分 `OBSERVED`、`REPORTED`、`INFERRED`、`PROPOSED` 和 `UNKNOWN`；
- 防止对因果、机制、泛化、SOTA、autonomy 和 scaling law 的过度表述；
- 根据新增、修正、空结果或负结果持续维护同一份实验计划。

## Skill 内容

```text
skills/plan-research-story/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── claim-evidence-rubric.md
    ├── cold-start-intake.md
    ├── literature-venue-positioning.md
    ├── output-schemas.md
    └── results-experiment-plan.md
```

关于 Codex Skill 的创建与安装，参见 [OpenAI Build skills 文档](https://learn.chatgpt.com/docs/build-skills)。

## License

[MIT License](LICENSE)

# 科学挖掘机 · Science Excavator

面向自然科学研究的思路打磨与科研英文润色 Skill，重点适用于生物学、化学、物理学、材料科学及相关实验研究。

围绕当前研究的核心科学问题，帮助完善研究动机、机制假设与方法设计，找到最值得开展的关键实验；同时改善英文的自然度和论证结构，减少模板化 AI 表达、重复限定与防御性写作。

## 主要能力

- **挖掘科学价值**：明确研究问题、可检验的假设，以及预期结果能够带来的认识增量。
- **按研究阶段推进**：早期 idea 优先完善整体思路，方案确定后逐步深入实验与实现细节。
- **提出建设性解决方案**：区分根本性缺陷、可修复不足和次要细节，优先采用改动适度、成本合理且有效的改进方法。
- **聚焦关键实验**：解释建议的实验解决什么不确定性、不同结果意味着什么，避免无限扩张实验清单。
- **打磨科研英文**：保留原意、专业术语、数据、公式与引用，去除空泛拔高、机械套话和层层自我辩护。
- **维护科学论证**：准确区分观察、相关性、因果证据与机制假设，把必要的证据边界说明清楚。

## 安装

下载仓库中的 [科学挖掘机.zip](./科学挖掘机.zip)，解压后将 `science-excavator` 文件夹放入 Agent 的技能目录。Codex 可使用 `~/.codex/skills/`。

仓库根目录的 `SKILL.md` 为技能源文件，`agents/openai.yaml` 提供 Codex 显示名称和默认调用提示。

## 使用示例

```text
使用 $science-excavator 帮我完善下面的自然科学研究想法。
关注核心科学问题，判断真正影响结论的关键不足，并给出下一步最值得做的实验。
```

```text
Use $science-excavator to polish this scientific manuscript.
Make the English natural and direct, remove defensive padding,
and preserve the scientific meaning and strength of evidence.
```

```text
使用 $science-excavator 把下面的中文科研段落改写为自然的学术英文，
减少 AI 腔，保留术语、数据、引用和原有论证力度。
```

科研讨论沿用用户指定的语言，中文讨论无需切换为英文。

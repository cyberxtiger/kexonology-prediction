# 超级预测仪表盘 · Superforecaster Prediction Dashboard

> 不是预测未来——是告诉你三件事：什么结构上不可能、什么已经闭合、你正站在哪个岔路口。

基于 Philip Tetlock 的超级预测方法论 × 16 位思想家框架（Tainter / Turchin / Minsky / Kahneman / Taleb / Baudrillard 等），将信号分析转化为结构化预判。

## 安装

```bash
# Hermes Agent
cp -r kexonology-prediction ~/.hermes/skills/

# Claude Code / Codex / 其他 agentskills.io 兼容工具
npx skills add <repo-url>
```

## 使用

```
> 2026年AI泡沫什么时候会破裂？

| 预判 | 置信度 | 当前状态 | 验证信号 | 时间窗口 |
|------|--------|---------|---------|---------|
| AI融资链在2026Q4-2027Q2出现关键断裂 | 65-70% | CoreWeave $14B债务；CAPE 42.18 | 连续两季收入不达预期 | 2026Q4-2027Q2 |
```

## 文件结构

```
SKILL.md                         # 核心方法论 + 五步预判逻辑
references/
  superforecasting-methodology.md # Tetlock 十诫完整版
```

## 许可

MIT

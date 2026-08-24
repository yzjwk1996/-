# 获客短视频创作 Skills

一套面向**内容创作者**的 Agent Skills 集合：解决"发了内容但没人咨询、没人付费"的问题，覆盖从**转化观诊断**到**获客脚本创作**的完整链路。

由 cangjie-skill（仓颉技能工坊）从两段公开视频方法论蒸馏产出，共 7 个可执行 skill，均通过独立 sub-agent 盲测（跨包混淆诱饵 0 容错，最终通过率 100%）。

## 包含的 Skills

| Skill | 作用 | 什么时候用 |
|---|---|---|
| `conversion-script-writer` | 获客型短视频脚本创作工作流（问题→解法→方案三段式 + 首触成交设计） | "帮我写条××行业的获客视频脚本""我发的教学视频没人咨询，帮我改成获客脚本" |
| `trigger-not-persuade` | 转化观总纲：付费靠触发不靠说服，含发布前自检 | "发了不少内容但没人付费，问题出在哪？" |
| `mirror-before-map` | 先做镜子再做地图：用"被理解的瞬间"开场 | "视频开头留不住人、完播率低、专业但没人共鸣" |
| `free-value-trust-anchor` | 免费给出真干货，前置结果建立信任锚点 | "干货都放出去了谁还买我的课？" |
| `cognitive-gap-content` | 制造认知缺口：让人看见自己不知道什么 | "怎么选题/起标题让人主动来咨询" |
| `identity-over-product` | 卖身份认同，不卖产品介绍 | "成交页写满课程参数，用户总说再考虑考虑" |
| `lower-threshold-not-price` | 降门槛不降价：把付费后第一步说清楚 | "卖不动，要不要降价？" |

每个 skill 目录包含：

- `SKILL.md` — 完整方法论（R 原文 / I 重述 / A1 案例 / A2 触发场景 / E 可执行步骤 / B 边界），frontmatter 含触发条件
- `test-prompts.json` — darwin-skill 兼容测试用例（含跨 skill 混淆诱饵）
- `test-results.md` — 独立盲测结果与回炉记录

## 安装

将需要的 skill 目录复制到宿主环境的 skills 目录即可（用户级安装后所有项目可用）：

```bash
# 用户级（推荐）
cp -r conversion-script-writer ~/.workbuddy/skills/
cp -r trigger-not-persuade ~/.workbuddy/skills/
# ...其他 skill 同理

# 或项目级（Claude Code / Cursor）
cp -r <skill-slug> <project>/.claude/skills/
cp -r <skill-slug> <project>/.cursor/skills/
```

## 使用示例

- "帮我写一条少儿编程培训的获客视频脚本" → `conversion-script-writer`
- "发了一百多条内容但没人付费，问题出在哪？" → `trigger-not-persuade`
- "我的成交页写满课程参数，用户总说再考虑考虑" → `identity-over-product`

## 测试与进化

所有 skill 均附带 darwin-skill 兼容的 `test-prompts.json`，可直接接入自动进化：

```bash
darwin evolve books/<skill-slug>/
```

## 内容来源声明

本仓库中的方法论为对两段公开网络视频（口播转写）的**蒸馏与再组织**，属于方法论层面的学习素材，原作者未署名：

1. 《让用户刷到就想付费的5个心法》（"付费是触发不是说服"）
2. 《获客型短视频》（"问题+解法+方案"三段式）

蒸馏与测试流程遵循 [cangjie-skill](https://github.com/kangarooking/cangjie-skill)（AGPL-3.0）的 RIA-TV++ 方法论。skill 内的原文引用为短引（≤150 字/段），用于可追溯性；如需商用，建议替换或核验引用内容。

## License

[MIT](./LICENSE)

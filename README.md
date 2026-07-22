# 互联网分析岗面试教练 · internet-analysis-interview

面向**中国大陆校招生**的互联网分析岗（经营分析 / 商业分析 / 数据分析）AI 面试教练 Skill。基于你的**真实简历事实**训练面试，覆盖面试准备、回答打磨、模拟面试、面试复盘全流程。

> 核心原则：**不虚构任何项目、职责、数据、结果或面经来源**；简历缺失的细节一律标「待补充」，绝不替你编造。

---

## 能做什么

| 能力 | 说明 |
|---|---|
| 📋 面试准备 | 结合简历 + 目标岗位/JD，产出定位、经历证据地图、自我介绍框架、高优题单与训练顺序 |
| 🔨 回答打磨 | 用 STAR 逐轮追问，把某段经历打磨成可直接开口的高分答案 |
| 🎭 模拟面试 | 三种角色（HR/综合面、业务一面、业务负责人/终面）× 两种模式（训练/实战） |
| 🔁 面试复盘 | 结束后给出关键风险与改进项 |
| 📊 六维能力评估 | 业务理解、结构化分析、数据与指标、决策与问题解决、执行与影响力、真实性与反思 |

三类岗位重点各有侧重（经营分析 / 商业分析 / 数据分析），且 **JD 优先于岗位标签**。

---

## 安装方法

这是一个纯 Markdown 规则型 Skill，**不含任何脚本**，可安全用于各类支持 Agent Skills 的工具。

### 方式一：克隆后放入 skills 目录（推荐）

```bash
git clone https://github.com/<your-username>/internet-analysis-interview.git
```

然后把整个 `internet-analysis-interview/` 文件夹（含 `SKILL.md` 和 `references/`）复制到你所用 Agent 的 skills 目录：

| Agent | Skills 目录 |
|---|---|
| WorkBuddy（用户级） | `~/.workbuddy/skills/` |
| WorkBuddy（项目级） | `<项目>/.workbuddy/skills/` |
| Claude Code | `~/.claude/skills/` |

> ⚠️ **文件夹名必须保持 `internet-analysis-interview`**，需与 `SKILL.md` 中的 `name` 字段完全一致，否则部分 Agent 无法识别。

### 方式二：直接下载单文件

如果你的 Agent 只支持单个 SKILL.md，可在本仓库直接下载 `SKILL.md`。不过本仓库的 `SKILL.md` 依赖 `references/` 目录下的 5 个规则模块，**建议整包安装**以获得完整能力。

---

## 如何使用

安装后，向你的 Agent 发送类似指令即可触发：

```
帮我准备互联网分析岗的面试，这是我的简历：[粘贴简历文本或附上文件]
目标岗位/JD：[粘贴 JD]
```

Agent 会自动：
1. 提取简历事实（缺失项标「待补充」）
2. 解析 JD → 映射六维能力、标出硬性要求
3. 产出面试准备诊断包 / 或进入模拟面试、回答打磨、复盘模式

---

## 目录结构

```
internet-analysis-interview/
├── SKILL.md                        # 主技能定义（路由 + 流程）
└── references/
    ├── competency-rubric.md        # 六维能力评估标准
    ├── interview-simulation.md     # 模拟面试规则
    ├── memory-policy.md            # 记忆与隐私策略
    ├── question-bank-policy.md     # 题库与面经管理
    └── role-playbooks.md           # 岗位与 Case 规则
```

---

## 隐私说明

- 简历、JD 等敏感原始材料**默认仅用于当前任务**，不会被自动长期保存。
- 能力判断均须附证据与日期，不自动修改评分标准或题库框架。

---

## License

MIT © 快被ai卷死了的阿卷

欢迎 Star / Fork / 提 Issue。如果它帮你拿到了 offer，回来告诉我一声就是最好的反馈 🎉

# Mermaid Skills for Claude Code

一套 Claude Code 技能集合，让 AI 生成更美观的 Mermaid 图表。这些技能通过精确的样式规则——配色方案、节点形状、连线规范——确保生成的图表开箱即用，无需手动调整。

## 技能列表

### [Mermaid 象限图创建器](skills/mermaid-quadrant-chart-creator/SKILL.md)

创建和优化 2x2 象限图——优先级矩阵、Gartner 魔力象限、SWOT 分析、艾森豪威尔矩阵等。

- 双维度交叉配色方案（蓝 × 绿 → 青 / 中性色），支持深色模式
- 支持直接样式和基于 class 的点样式
- 通过 YAML frontmatter 配置主题变量
- 非 ASCII 文本自动加引号，防止渲染错误

#### 示例：优先级矩阵

```mermaid
---
config:
  themeVariables:
    quadrant1Fill: "#C6E5DF4F"
    quadrant2Fill: "#C6F2C04F"
    quadrant3Fill: "#EBF0EE4F"
    quadrant4Fill: "#C6D8FE4F"
---
quadrantChart
    title "任务优先级矩阵"
    x-axis "低工作量" --> "高工作量"
    y-axis "低影响力" --> "高影响力"
    quadrant-1 "计划"
    quadrant-2 "优先处理"
    quadrant-3 "委派"
    quadrant-4 "排期"
    "修复登录bug": [0.2, 0.9]
    "重构认证模块": [0.8, 0.7]
    "更新文档": [0.3, 0.2]
    "添加SSO": [0.9, 0.8]
```

### [Mermaid 流程图格式化器](skills/mermaid-flowchart-formatter/SKILL.md)

为流程图提供统一的视觉规范。

- 标准化节点形状：胶囊形（开始/结束）、六边形（决策）、圆角矩形（普通节点）
- 彩色连线：绿色表示"是"，红色表示"否"，灰色为默认
- 连线索引校验，防止越界渲染错误
- 子图虚线边框样式

#### 示例：知识卡片插入流程

格式化前（默认输出）：

```mermaid
flowchart TD
    A["新知识"] --> B{"已有主题？"}
    B -- "是" --> C("定位相邻卡片")
    B -- "否" --> D("创建主题")

    subgraph FindCard["插入卡片"]
        E{"存在下一层？"}
        E -- "是" --> F("找到末尾卡片")
        F --> G("ID +1")
        E -- "否" --> H("创建首张卡片")
    end
    C --> E
    G & H --> K(["整合卡片"])

    D --> J("分配ID<br>更新 0.md")
```

格式化后（统一形状、配色和子图样式）：

```mermaid
flowchart TD
    A(["新知识"]) --> B{{"已有主题？"}}
    B -- "是" --> C("定位相邻卡片")
    B -- "否" --> D("创建主题")

    subgraph FindCard["插入卡片"]
        E{{"存在下一层？"}}
        E -- "是" --> F("找到末尾卡片")
        F --> G("ID +1")
        E -- "否" --> H("创建首张卡片")
    end

    C --> E
    G & H --> K(["整合卡片"])

    D --> J("分配ID<br>更新 0.md")

    %%节点样式
    classDef default fill:#E2EAFE4F,stroke:#5A88F6AF
    classDef endNode fill:#DDF4D84F,stroke:#7DCF62AF
    classDef decisionNode fill:#FCEBD34f,stroke:#F6AA4BAF

    %%连线样式
    linkStyle default stroke:#666666AF,stroke-width:2px
    linkStyle 1,3 stroke:#339933AF,stroke-width:2px
    linkStyle 2,5 stroke:#DD3333AF,stroke-width:2px

    %%节点分类
    class A,K endNode
    class B,E decisionNode

    %%子图样式
    style FindCard fill:#E2EAFE3F,stroke:#6666669F,stroke-width:1px,stroke-dasharray: 5 5
```

主要变化：
- **节点形状**：`[text]` → `([text])` 用于开始/结束，`{text}` → `{{text}}` 用于决策
- **连线颜色**："是"连线（1,3）为绿色，"否"连线（2,5）为红色，其余为灰色
- **节点分类**：开始/结束节点使用绿色填充，决策节点使用橙色填充
- **子图**：虚线边框加浅色填充

## 工作原理

每个技能是一个 `SKILL.md` 文件，Claude Code 根据文件头部 YAML frontmatter 中的 `description` 自动匹配。当你要求 AI 创建或修改 Mermaid 图表时，匹配的技能会将精确的样式规则注入生成过程——无需手动调整。

## 许可证

Apache 2.0

---

[English](README.md)

# Mermaid Skills for Claude Code

A collection of Claude Code skills that teach AI to produce beautifully styled Mermaid diagrams. Instead of plain default output, these skills provide precise styling rules — color schemes, node shapes, link conventions — so that generated diagrams are presentation-ready out of the box.

## Skills

### [Mermaid Quadrant Chart Creator](skills/mermaid-quadrant-chart-creator/SKILL.md)

Creates and optimizes 2x2 quadrant diagrams — priority matrices, Gartner Magic Quadrants, SWOT analysis, Eisenhower matrices, and more.

- Two-dimension color crossing scheme (Blue × Green → Teal / Neutral) with dark mode support
- Direct and class-based point styling
- Theme variable configuration via YAML frontmatter
- Non-ASCII text quoting rules to prevent rendering errors

#### Example: Priority Matrix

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
    title Task Priority Matrix
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 "Plan"
    quadrant-2 "Do First"
    quadrant-3 "Delegate"
    quadrant-4 "Schedule"
    "Fix login bug": [0.2, 0.9]
    "Refactor auth module": [0.8, 0.7]
    "Update docs": [0.3, 0.2]
    "Add SSO": [0.9, 0.8]
```

### [Mermaid Flowchart Formatter](skills/mermaid-flowchart-formatter/SKILL.md)

Formats process flow diagrams with consistent visual conventions.

- Standardized node shapes: capsule for Start/End, hexagon for Decision, rounded rectangle for Regular
- Color-coded links: green for "Yes", red for "No", gray for default
- Link index validation to prevent out-of-bounds rendering errors
- Subgraph styling with dashed borders

#### Example: Knowledge Card Insertion Flow

Before (plain default output):

```mermaid
flowchart TD
    A["New knowledge"] --> B{"Existing topic?"}
    B -- "Yes" --> C("Locate adjacent card")
    B -- "No" --> D("Create topic")

    subgraph FindCard["Insert Card"]
        E{"Exist next layer?"}
        E -- "Yes" --> F("Find last card")
        F --> G("Add ID +1")
        E -- "No" --> H("Create first card")
    end
    C --> E
    G & H --> K(["Integrate card"])

    D --> J("Assign ID<br>Update 0.md")
```

After (formatted with consistent shapes, colors, and subgraph styling):

```mermaid
flowchart TD
    A(["New knowledge"]) --> B{{"Existing topic?"}}
    B -- "Yes" --> C("Locate adjacent card")
    B -- "No" --> D("Create topic")

    subgraph FindCard["Insert Card"]
        E{{"Exist next layer?"}}
        E -- "Yes" --> F("Find last card")
        F --> G("Add ID +1")
        E -- "No" --> H("Create first card")
    end

    C --> E
    G & H --> K(["Integrate card"])

    D --> J("Assign ID<br>Update 0.md")

    %%Node styles
    classDef default fill:#E2EAFE4F,stroke:#5A88F6AF
    classDef endNode fill:#DDF4D84F,stroke:#7DCF62AF
    classDef decisionNode fill:#FCEBD34f,stroke:#F6AA4BAF

    %%Link styles
    linkStyle default stroke:#666666AF,stroke-width:2px
    linkStyle 1,3 stroke:#339933AF,stroke-width:2px
    linkStyle 2,5 stroke:#DD3333AF,stroke-width:2px

    %%Node classes
    class A,K endNode
    class B,E decisionNode

    %%Subgraph style
    style FindCard fill:#E2EAFE3F,stroke:#6666669F,stroke-width:1px,stroke-dasharray: 5 5
```

Key changes:
- **Node shapes**: `[text]` → `([text])` for Start/End, `{text}` → `{{text}}` for Decision
- **Link colors**: "Yes" links (1,3) are green, "No" links (2,5) are red, others are gray
- **Node classes**: Start/End nodes get green fill, decision nodes get orange fill
- **Subgraph**: Dashed border with light fill

## How It Works

Each skill is a `SKILL.md` file that Claude Code loads based on the skill's `description` in the YAML frontmatter. When you ask Claude to create or modify a Mermaid diagram, the matching skill injects precise styling rules into the generation process — no manual tweaking required.

## License

Apache 2.0

---

[中文文档](README.zh.md)

# PRD Template Reference

Complete template structure for high-quality Product Requirements Documents.

---

## 0. Document Guide Area (Quote Block)

```markdown
> 引用样式
> 1. 需求文档只是你思考的沉淀，它既是思维框架，也可能思维枷锁。
> 2. 形式不重要，重要的是你能否表达清楚。
> 3. 本文档命名规范：`PRD | ${需求名称}`，数据相关命名 `数据 | ${需求名称}`。
```

## 1. Background (📝 背景)

**Purpose**: Describe why this requirement is needed

**Required Elements**:
- **As-Is (现状)**: Current problems, pain points, or inefficiencies
  - Information scattered?
  - Complicated operations?
  - Low efficiency?
- **Opportunity (机会)**: Value of solving this problem

## 2. Goals (🎯 目标)

**Purpose**: Clear objectives for this requirement

**Format**: Ordered list (1. 2. 3.)

**Examples**:
- Improve retention rate by +5pp
- Collect complete user email addresses
- Clearly track distribution status

## 3. Scope (🔭 范围)

**Purpose**: Define what will be done and affected

**Format**: Break down by frontend/backend/mobile or by role

**Example**:
1. Student-facing frontend site: ...
2. Admin backend site: ...

## 4. Process (🔗 流程)

**Purpose**: Visualize core business logic

**Required Elements**:
- **Business Flow Diagram** (Mermaid `graph TD` or `sequenceDiagram`)
- **State Transition Diagram** (Mermaid `stateDiagram-v2`) - for approval/order flows

**Format**:
- Brief text explanation above diagram
- Mermaid code block

```mermaid
graph TD
    A[User] --> B[Action]
    B --> C{Decision}
    C -->|Yes| D[Result 1]
    C -->|No| E[Result 2]
```

## 5. Requirement Details (💻 需求详情)

**Purpose**: Comprehensive requirement specifications

**Table Structure**:

| Page Module | Details | Interaction/Notes |
|:---|:---|:---|
| Page Name | 1. Rule 1...<br>2. Rule 2...<br>3. Exception logic... | Describe interaction or attach Figma/Sketch prototype |

**Coverage Requirements**:
- Normal scenarios
- Exception scenarios (network failure, validation failure)
- Edge cases (empty data)
- Field-level definitions (required, type, length, default value)

## 6. Data Tracking (📊 数据埋点)

**Purpose**: Define user behavior to track

**Table Structure**:

| Event Name | Event ID (snake_case) | Description | Parameter Name | Parameter Values | Notes |
|:---|:---|:---|:---|:---|:---|
| Page View | `page_view_xxx` | Opening xx page | `source` | `banner/list` | - |
| Button Click | `click_submit` | Clicking submit button | `status` | `success/fail` | - |

**Analysis Approach**:
1. List questions you want to answer
2. Define metrics to measure those questions

---

## Quality Rubric

### Excellent (9-10 points)
- All sections present and complete
- Mermaid diagrams are clear and correct
- Tables are comprehensive and well-structured
- Coverage of all scenarios (normal, exception, edge cases)
- Professional terminology throughout

### Good (7-8 points)
- All major sections present
- Minor gaps in detail coverage
- Diagrams present but may need clarification
- Some exception/edge cases missing

### Needs Improvement (5-6 points)
- Missing one or more required sections
- Tables incomplete or poorly structured
- Missing Mermaid diagrams
- Vague descriptions, lacks specifics

### Poor (1-4 points)
- Multiple missing sections
- No structure or organization
- Incomplete or placeholder content
- Not usable for development

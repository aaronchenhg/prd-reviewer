---
name: prd-reviewer
description: PRD document quality review and assessment. Use this skill when Claude needs to review, audit, or evaluate Product Requirements Documents (PRD) for: (1) Checking completeness of all required sections, (2) Validating structure and formatting standards, (3) Ensuring Mermaid diagrams and tables are present, (4) Assessing quality of requirements details, (5) Verifying data tracking coverage, or any other PRD quality assessment tasks
---

# PRD Reviewer

Professional PRD document quality assessment based on industry standards from top internet companies.

## Quick Start

To review a PRD document:

1. Read the PRD document provided by the user
2. Load the reference template for comparison:
   ```
   Read references/prd-template.md
   ```
3. Use the checklist below to systematically evaluate each section

## Review Checklist

### 1. Document Structure (Required Sections)

A complete PRD MUST contain all of the following sections:

- [ ] **0. Document Guide** (Quote Block with naming convention)
- [ ] **1. Background (背景)** - As-Is analysis + Opportunity
- [ ] **2. Goals (目标)** - Clear, measurable objectives (numbered list)
- [ ] **3. Scope (范围)** - System/page scope by role
- [ ] **4. Process (流程)** - Mermaid diagrams (flowchart/state diagram)
- [ ] **5. Requirement Details (需求详情)** - Table format with full details
- [ ] **6. Data Tracking (数据埋点)** - Table format with event definitions

### 2. Quality Standards

#### Background Section
- [ ] Clearly states current problems/pain points (As-Is)
- [ ] Explains opportunity value
- [ ] Avoids vague descriptions

#### Goals Section
- [ ] Uses numbered list format (1. 2. 3.)
- [ ] Goals are specific and measurable
- [ ] Includes both functional and data targets where applicable

#### Scope Section
- [ ] Clearly defines affected systems
- [ ] Breaks down by role (frontend/backend/mobile)
- [ ] Specific about what changes

#### Process Section
- [ ] Contains Mermaid flowchart or sequence diagram
- [ ] Contains state diagram if applicable (status transitions)
- [ ] Brief text explanation before/after diagrams
- [ ] Diagrams are syntactically correct

#### Requirement Details Section
- [ ] Uses Markdown table format
- [ ] Columns: Page/Module, Details, Interaction/Notes
- [ ] Covers normal, exception, and edge cases
- [ ] Includes field-level definitions (required, type, length, default)

#### Data Tracking Section
- [ ] Uses Markdown table format
- [ ] Columns: Event Name, Event ID, Description, Parameters, Values, Notes
- [ ] Event IDs use snake_case
- [ ] Covers key user behaviors in the flow

### 3. Formatting Standards

- [ ] Uses emoji decorators in section headers (📝, 🎯, 🔭, 🔗, 💻, 📊)
- [ ] Professional terminology (PV/UV, CRUD, Toast, etc.)
- [ ] Consistent heading hierarchy
- [ ] Proper Mermaid syntax

## Review Output Format

Provide feedback in this structured format:

```markdown
# PRD Review Report

## Overall Score: X/10

### ✅ Strengths
- List what the PRD does well

### ⚠️ Missing Sections
- List any missing required sections

### 🔧 Improvements Needed
#### Section: [Section Name]
- **Issue**: Description
- **Suggestion**: How to fix

### 📊 Checklist Summary
- Document Structure: X/7 complete
- Quality Standards: X/Y met
- Formatting: X/Z compliant
```

## Reference Materials

- **Full PRD Template**: See `references/prd-template.md` for complete structure
- **Quality Checklist**: See `references/checklist.md` for detailed rubric

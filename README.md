# PRD Reviewer

Professional PRD (Product Requirements Document) quality assessment skill based on industry standards from top internet companies.

## Overview

This skill provides comprehensive PRD document review capabilities, ensuring product requirements are complete, well-structured, and ready for development teams. It evaluates PRDs against industry-standard quality rubrics covering document structure, content quality, data tracking, formatting, and team usability.

## Features

- **Structured Review Checklist**: Systematic evaluation of all PRD sections
- **Quality Scoring**: 100-point scoring system with detailed rubric
- **Standards-Based**: Aligned with top internet company PRD standards
- **Mermaid Diagram Validation**: Ensures proper flowchart and state diagram syntax
- **Table Format Verification**: Validates requirement details and data tracking tables
- **Actionable Feedback**: Provides specific, actionable improvement suggestions

## Quick Start

### Basic Usage

When you need to review a PRD document:

```
"Review this PRD document for quality and completeness"
```

The skill will:
1. Analyze the PRD structure against the required sections
2. Evaluate content quality for each section
3. Check Mermaid diagram syntax and completeness
4. Validate table formatting and data coverage
5. Provide a comprehensive review report with scores

## Required PRD Structure

A complete PRD must contain all of the following sections:

1. **0. Document Guide** - Naming convention and guidelines
2. **1. Background (📝 背景)** - As-Is analysis + Opportunity
3. **2. Goals (🎯 目标)** - Clear, measurable objectives
4. **3. Scope (🔭 范围)** - System/page scope by role
5. **4. Process (🔗 流程)** - Mermaid diagrams (flowchart/state diagram)
6. **5. Requirement Details (💻 需求详情)** - Table format with full specifications
7. **6. Data Tracking (📊 数据埋点)** - Table format with event definitions

## Scoring Guide

| Score Range | Quality Level | Description |
|:---|:---|:---|
| 90-100 | Excellent | Production-ready, minimal questions |
| 75-89 | Good | Minor clarifications needed |
| 60-74 | Fair | Several gaps, needs revision |
| < 60 | Poor | Major rewrite required |

## Installation

### Via Everything Claude Code Configurator

```bash
everything-claude-code:configure-ecc
```

Select `prd-reviewer` from the available skills.

### Manual Installation

Copy this directory to your Claude skills folder:

```bash
# User-level installation
cp -r prd-reviewer ~/.claude/skills/

# Project-level installation
cp -r prd-reviewer .claude/skills/
```

## Project Structure

```
prd-reviewer/
├── SKILL.md              # Main skill definition
├── README.md             # This file
└── references/
    ├── prd-template.md   # Complete PRD template reference
    └── checklist.md      # Detailed quality rubric
```

## Review Checklist Summary

### Document Structure (15 points)
- Document guide with naming convention
- Background with As-Is analysis
- Goals with measurable objectives
- Scope defined by role
- Process with Mermaid diagrams
- Requirement details in table format
- Data tracking in table format

### Content Quality (35 points)
- Thorough problem analysis
- Specific success criteria
- Clear in/out of scope items
- Complete user journey flows
- Exception and edge case coverage
- Field-level definitions

### Data Tracking Quality (20 points)
- Key user action events
- Page view tracking
- Conversion funnel events
- Event specifications with parameters
- Analysis value assessment

### Formatting & Style (15 points)
- Emoji decorators in headers
- Consistent heading hierarchy
- Professional terminology
- Proper Mermaid syntax

### Team Usability (15 points)
- Unambiguous requirements
- Technical considerations
- Acceptance criteria defined
- Test case coverage

## Common Issues Flagged

1. **Missing exception handling**: Requirements only cover happy path
2. **Vague descriptions**: "User-friendly interface" without specifics
3. **Incomplete field specs**: Missing type, length, validation rules
4. **No state management**: Unclear what happens after actions
5. **Missing analytics**: No data tracking defined
6. **Inconsistent terminology**: Same concept called different names
7. **No prioritization**: All features presented as equal importance

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests to improve the PRD review criteria and templates.

## License

MIT License

## References

This skill is based on PRD standards and best practices from leading internet companies and product management resources.

# PRD Quality Checklist

Detailed rubric for comprehensive PRD document review.

---

## Section 1: Document Structure (15 points)

### 1.1 Document Guide (2 points)
- [ ] Quote block present with naming convention
- [ ] Follows `PRD | ${需求名称}` or `数据 | ${需求名称}` format

### 1.2 Background (3 points)
- [ ] As-Is analysis clearly identifies current problems
- [ ] Pain points are specific and concrete
- [ ] Opportunity value is explained

### 1.3 Goals (3 points)
- [ ] Uses ordered list format (1. 2. 3.)
- [ ] Goals are measurable and specific
- [ ] Includes functional targets
- [ ] Includes data targets where applicable

### 1.4 Scope (2 points)
- [ ] Clearly defines affected systems/pages
- [ ] Organized by role (frontend/backend/admin)
- [ ] Changes are specific, not vague

### 1.5 Process (3 points)
- [ ] Mermaid business flow diagram present
- [ ] State diagram for status transitions (if applicable)
- [ ] Diagrams are syntactically correct
- [ ] Brief text explanation provided

### 1.6 Requirement Details (2 points)
- [ ] Uses Markdown table format
- [ ] Required columns present: Module, Details, Interaction

### 1.7 Data Tracking (2 points)
- [ ] Uses Markdown table format
- [ ] Required columns present: Event Name, Event ID, Description, Parameters

---

## Section 2: Content Quality (35 points)

### 2.1 Background Quality (5 points)
- [ ] Problem analysis is thorough
- [ ] Quantified data where possible (e.g., "takes 5 minutes", "3 systems involved")
- [ ] Connection to business value is clear

### 2.2 Goals Quality (5 points)
- [ ] Each goal has clear success criteria
- [ ] Goals are realistic and achievable
- [ ] Goals align with business objectives
- [ ] Goals are prioritized if multiple

### 2.3 Scope Quality (5 points)
- [ ] In-scope items are clearly listed
- [ ] Out-of-scope items identified (optional but good)
- [ ] Dependencies noted if any
- [ ] Phasing/iterations considered if complex

### 2.4 Process Quality (10 points)
- [ ] Flow covers complete user journey
- [ ] Decision points are clearly marked
- [ ] Error/exception paths shown
- [ ] System boundaries are clear
- [ ] State transitions are complete (no orphan states)
- [ ] Actor roles are clearly defined

### 2.5 Requirement Details Quality (10 points)
- [ ] Normal user flows fully specified
- [ ] Exception cases covered (network errors, validation failures)
- [ ] Edge cases considered (empty states, limits, boundaries)
- [ ] Field definitions complete:
  - [ ] Required/optional status
  - [ ] Data type
  - [ ] Length constraints
  - [ ] Default values
  - [ ] Validation rules
- [ ] UI/UX specifications sufficient for implementation
- [ ] Backend requirements clear (API, database, business logic)

---

## Section 3: Data Tracking Quality (20 points)

### 3.1 Event Coverage (8 points)
- [ ] All key user actions have corresponding events
- [ ] Page views tracked for all major pages
- [ ] Conversion funnel events defined
- [ ] Error/failure events captured

### 3.2 Event Specifications (8 points)
- [ ] Event IDs follow snake_case convention
- [ ] Event IDs are descriptive and consistent
- [ ] Parameters are well-defined
- [ ] Parameter values are enumerated
- [ ] Each event has clear purpose

### 3.3 Analysis Value (4 points)
- [ ] Events support answering business questions
- [ ] Key metrics can be derived from events
- [ ] A/B test ready (dimensions for segmentation)

---

## Section 4: Formatting & Style (15 points)

### 4.1 Visual Elements (5 points)
- [ ] Emoji decorators used in section headers
- [ ] Consistent heading hierarchy (##, ###, ####)
- [ ] Tables are properly aligned
- [ ] Code blocks used for technical content

### 4.2 Terminology (5 points)
- [ ] Professional product terminology used:
  - PV/UV (page views/unique visitors)
  - CRUD operations
  - Toast/messages
  - State machine
  - Conversion rate, etc.
- [ ] Terminology is consistent throughout
- [ ] No ambiguous language

### 4.3 Language (5 points)
- [ ] Concise and clear writing
- [ ] Active voice preferred
- [ ] No redundancy
- [ ] Professional but approachable tone

---

## Section 5: Usability for Teams (15 points)

### 5.1 Developer Usability (8 points)
- [ ] Requirements are unambiguous
- [ ] Technical considerations noted
- [ ] API specifications sufficient
- [ ] Database schema implications clear
- [ ] Implementation sequence suggested if needed

### 5.2 QA Usability (7 points)
- [ ] Acceptance criteria defined
- [ ] Test cases can be derived from requirements
- [ ] Edge cases identified for testing
- [ ] Performance criteria specified if applicable

---

## Scoring Guide

| Score Range | Quality Level | Description |
|:---|:---|:---|
| 90-100 | Excellent | Production-ready, minimal questions |
| 75-89 | Good | Minor clarifications needed |
| 60-74 | Fair | Several gaps, needs revision |
| < 60 | Poor | Major rewrite required |

## Common Issues to Flag

1. **Missing exception handling**: Requirements only cover happy path
2. **Vague descriptions**: "User-friendly interface" without specifics
3. **Incomplete field specs**: Missing type, length, validation rules
4. **No state management**: Unclear what happens after actions
5. **Missing analytics**: No data tracking defined
6. **Inconsistent terminology**: Same concept called different names
7. **No prioritization**: All features presented as equal importance

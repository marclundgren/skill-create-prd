# PRD Template

Use this structure when creating a PRD. Adapt sections as needed based on the product/feature complexity.

---

## Document Header

```markdown
# PRD: [Product/Feature Name]

**Author:** [Name]
**Created:** [Date]
**Last Updated:** [Date]
**Status:** [Draft | In Review | Approved]
**Version:** [1.0]
```

---

## 1. Overview

### 1.1 Summary
A 2-3 sentence executive summary of the product/feature.

### 1.2 Problem Statement
What problem are we solving? Why does it matter?

### 1.3 Goals and Objectives
- **Primary Goal:** The main outcome we're trying to achieve
- **Secondary Goals:** Additional benefits or outcomes
- **Success Metrics:** How we'll measure success (KPIs)

### 1.4 Non-Goals (Out of Scope)
Explicitly state what this PRD does NOT cover. This prevents scope creep.

---

## 2. Users and Stakeholders

### 2.1 Target Users
| Persona | Description | Primary Need |
|---------|-------------|--------------|
| [Persona 1] | Brief description | What they need most |
| [Persona 2] | Brief description | What they need most |

### 2.2 User Stories
Format: "As a [persona], I want to [action] so that [benefit]"

**Must Have:**
- As a [user], I want to [do something] so that [benefit]
- ...

**Should Have:**
- ...

**Could Have:**
- ...

### 2.3 Stakeholders
| Role | Name/Team | Responsibility |
|------|-----------|----------------|
| Product Owner | | Final decisions on scope |
| Engineering Lead | | Technical feasibility |
| Design Lead | | UX/UI decisions |
| QA Lead | | Test strategy |

---

## 3. Requirements

### 3.1 Functional Requirements

#### Feature 1: [Name]
**Description:** What this feature does

**Requirements:**
| ID | Requirement | Priority | Acceptance Criteria |
|----|-------------|----------|---------------------|
| F1.1 | [Requirement] | Must Have | [How we know it's done] |
| F1.2 | [Requirement] | Should Have | [How we know it's done] |

#### Feature 2: [Name]
(Repeat structure as needed)

### 3.2 Non-Functional Requirements

| Category | Requirement | Target | Notes |
|----------|-------------|--------|-------|
| Performance | Page load time | < 2 seconds | On 3G connection |
| Scalability | Concurrent users | 10,000 | Peak load |
| Availability | Uptime | 99.9% | Monthly average |
| Security | Authentication | OAuth 2.0 | With MFA option |
| Accessibility | WCAG compliance | Level AA | All public pages |

---

## 4. User Experience

### 4.1 User Flow
Describe the primary user journey, step by step:

1. User lands on [page/screen]
2. User takes [action]
3. System responds with [result]
4. ...

### 4.2 Wireframes/Mockups
Link to or embed design artifacts:
- [Figma/Sketch link]
- [Embedded images if available]

### 4.3 Edge Cases
| Scenario | Expected Behavior |
|----------|-------------------|
| User has no data | Show empty state with CTA |
| Network timeout | Display retry option |
| Invalid input | Show inline validation error |

---

## 5. Technical Considerations

### 5.1 System Architecture
High-level overview of how this fits into the existing system.

### 5.2 Dependencies
| Dependency | Type | Status | Risk Level |
|------------|------|--------|------------|
| [External API] | External | Available | Low |
| [Internal Service] | Internal | In Development | Medium |

### 5.3 Data Requirements
- What data needs to be stored?
- Data retention policies
- Privacy considerations (PII, GDPR, etc.)

### 5.4 Integration Points
- APIs to be consumed
- APIs to be exposed
- Third-party services

---

## 6. Constraints and Assumptions

### 6.1 Constraints
- **Technical:** [e.g., Must work with legacy system X]
- **Business:** [e.g., Must launch before Q2]
- **Resource:** [e.g., Limited to 2 engineers]

### 6.2 Assumptions
- [Assumption 1] - If false, [impact]
- [Assumption 2] - If false, [impact]

### 6.3 Risks
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | High/Med/Low | High/Med/Low | [Strategy] |

---

## 7. Release Criteria

### 7.1 Launch Requirements
- [ ] All "Must Have" features complete
- [ ] Performance benchmarks met
- [ ] Security review passed
- [ ] Documentation complete
- [ ] Support team trained

### 7.2 Rollout Strategy
- **Phase 1:** [e.g., Internal testing]
- **Phase 2:** [e.g., Beta with 5% of users]
- **Phase 3:** [e.g., Full rollout]

### 7.3 Rollback Plan
Steps to revert if critical issues are discovered post-launch.

---

## 8. Appendix

### 8.1 Glossary
| Term | Definition |
|------|------------|
| [Term] | [Definition] |

### 8.2 References
- [Link to related documents]
- [Link to research/data]

### 8.3 Change Log
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Name] | Initial draft |

---

## Notes for Using This Template

1. **Not all sections are required** - Adapt based on complexity
2. **For small features** - Focus on: Overview, Requirements, User Experience
3. **For major initiatives** - Use full template with detailed technical sections
4. **Living document** - Update as requirements evolve
5. **Link, don't duplicate** - Reference external docs rather than copying

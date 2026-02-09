# 10. Quality Measurements

Quality measurements are recorded at the end of each sprint to evaluate and improve the overall quality of the **Conco-ordinates** codebase. The following metrics are tracked as required:
- Size
- Duplication
- Documentation
- Complexity
- Technical debt
- Security vulnerabilities
- Code convention violations

Automated CI and static analysis tools (GitHub Actions and SonarQube/SonarCloud) are used to collect and monitor these metrics.

---

## Sprint 1 Quality Measurements

Sprint 1 was a **planning and design sprint**. The team focused on requirements analysis, backlog creation, architecture design, UI prototyping, and repository/tooling setup. No production source code was implemented during this sprint.

As a result, quality metrics reflect the **absence of executable code**, not missing data.

| Metric | Sprint 1 Observation |
|------|----------------------|
| Size | 0 production source files |
| Duplication | 0 duplicated lines (no code present) |
| Documentation | Design documentation only (Wiki, diagrams) |
| Complexity | 0 (no executable logic) |
| Technical Debt | 0 (no code smells detected) |
| Security Vulnerabilities | 0 |
| Code Convention Violations | 0 |

### Actions Taken (Sprint 1)
- GitHub repository and branching strategy established.
- CI workflows and static analysis tooling configured.
- Quality measurement process defined for future sprints.

---

## Sprint 2 Quality Measurements

Sprint 2 introduced **initial implementation** of core functionality along with automated quality checks.

Quality data was collected using:
- GitHub Actions (CI)
- SonarQube / SonarCloud static analysis

| Metric | Sprint 2 Observation |
|------|----------------------|
| Size | Initial production code introduced |
| Duplication | No critical duplication reported by static analysis |
| Documentation | Inline documentation and unit test descriptions added |
| Complexity | Within acceptable limits for early implementation |
| Technical Debt | Low, monitored through SonarQube |
| Security Vulnerabilities | No critical vulnerabilities detected |
| Code Convention Violations | Minor issues detected and resolved |

CI and static analysis results are available here:
https://github.com/das-bhaskar/Conco-ordinates/actions

---

## Actions Taken to Improve Quality Metrics

### Technical Debt
- Static analysis identified minor code smells.
- Improvements were addressed through code reviews and follow-up commits.

Example pull request addressing code quality, testing, and maintainability:
https://github.com/das-bhaskar/Conco-ordinates/pull/139

---

### Security Vulnerabilities
- Static analysis reported **no critical security vulnerabilities**.
- CI checks and dependency management are used to prevent vulnerabilities from being introduced.

---

### Code Convention Violations
- Minor naming and formatting issues were identified during pull-request reviews.
- Issues were corrected before merge based on reviewer feedback.

---

### Complexity, Duplication, and Readability
- Code reviews focused on keeping functions small and readable.
- Duplication was avoided through reuse of shared logic.
- Refactoring actions were taken where needed.

🔗 **Refactoring actions related to complexity, duplication, readability, and design quality are documented in:**  
**Section 9 – Refactoring Report**

---

## Evolution of Quality Metrics Across Sprints

The table below shows the evolution of quality metrics across Sprint 1 and Sprint 2.

| Metric | Sprint 1 | Sprint 2 |
|------|----------|----------|
| Size | 0 code | Initial codebase |
| Duplication | None | None detected |
| Documentation | Design-only | Code + tests |
| Complexity | None | Acceptable |
| Technical Debt | None | Low |
| Security Vulnerabilities | None | None detected |
| Code Convention Violations | None | Reduced after reviews |

A visual chart illustrating these trends will be added in future sprints as more data points become available.

---

## Summary

Quality measurements are actively monitored and improved through:
- Automated CI pipelines
- Static analysis tools
- Code reviews and refactoring activities

As the project evolves, quantitative values and graphical trend charts will be introduced to reflect long-term quality evolution.
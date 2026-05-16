# Cybersecurity Skills Cheatsheet for Codex

Perspective: CISO-oriented, operationally useful, and safe for authorized defensive work. Each entry is a reusable skill idea you can implement as a `SKILL.md` in Codex.

## CISO Rules for Cybersecurity Skills

- Scope first: require explicit authorization, target boundaries, time window, and allowed techniques before any assessment workflow.
- Prefer prevention, detection, validation, and documentation over exploit execution.
- Never include instructions for credential theft, persistence, stealth, destructive actions, or exfiltration.
- Make outputs audit-ready: include assumptions, evidence, risk rating, business impact, and recommended owner.
- Build skills around repeatable workflows, not one-off prompts.
- Put long standards, schemas, and checklists in `references/`; keep `SKILL.md` concise.
- Use scripts only for deterministic, non-destructive tasks such as parsing scanner output, validating configs, or formatting reports.

## Skill Entry Format

Use this structure when creating each skill:

```yaml
---
name: skill-name
description: What the skill does and exactly when Codex should use it.
---
```

Then include:

- Purpose
- Required inputs
- Workflow
- Safety boundaries
- Evidence to collect
- Output format
- References or scripts to load only when needed

## 20 Cybersecurity Skill Entries

### 1. security-risk-triage

**Use for:** Rapidly triaging security findings, incidents, audit gaps, and engineering questions into business risk.

**Description idea:** Use when Codex must classify cybersecurity issues by likelihood, impact, affected assets, compensating controls, and recommended response priority.

**Recommended workflow:**

- Identify asset, data classification, exposure, and affected business process.
- Map technical issue to business impact.
- Assign severity using a consistent model such as CVSS plus business context.
- Recommend owner, remediation target date, and interim mitigation.

**Outputs:** Risk summary, severity, rationale, immediate actions, long-term fix, residual risk.

### 2. secure-code-review

**Use for:** Reviewing application code for security defects before merge.

**Description idea:** Use when Codex is asked to review source code for authentication, authorization, injection, secrets handling, crypto misuse, unsafe deserialization, SSRF, file upload, or logging risks.

**Recommended workflow:**

- Inspect trust boundaries and data flows first.
- Prioritize exploitable bugs over style concerns.
- Verify whether controls exist server-side.
- Recommend concrete patches and tests.

**Outputs:** Findings ordered by severity with file and line references, exploitability notes, and test gaps.

### 3. threat-modeling

**Use for:** Designing or reviewing systems before release.

**Description idea:** Use when Codex must produce or update a threat model for an application, API, cloud service, data pipeline, AI system, or third-party integration.

**Recommended workflow:**

- Identify assets, actors, trust boundaries, entry points, and abuse cases.
- Apply STRIDE or a locally defined model.
- Rank threats by business impact and control maturity.
- Produce backlog-ready mitigations.

**Outputs:** System summary, data flow assumptions, threat table, controls, residual risks.

### 4. cloud-security-posture

**Use for:** Reviewing AWS, Azure, or GCP configurations.

**Description idea:** Use when Codex must assess cloud IAM, networking, storage, logging, encryption, backup, and public exposure posture from configs, IaC, or scanner output.

**Recommended workflow:**

- Confirm cloud provider and account scope.
- Review identity, network paths, data stores, logging, and internet exposure.
- Flag public access, excessive privileges, missing encryption, and weak monitoring.
- Recommend least-privilege and guardrail improvements.

**Outputs:** Findings, affected resources, risk, fix commands or IaC changes where appropriate.

### 5. iam-least-privilege-review

**Use for:** Reviewing users, groups, roles, service accounts, and policies.

**Description idea:** Use when Codex must assess IAM policy scope, privilege escalation paths, dormant access, service account exposure, or role trust relationships.

**Recommended workflow:**

- Identify human vs workload identities.
- Compare granted privileges to required job function.
- Detect wildcard permissions, broad admin roles, and risky trust policies.
- Recommend scoped policies and access lifecycle controls.

**Outputs:** Overprivileged identities, risky permissions, business owner questions, revised policy guidance.

### 6. vulnerability-management

**Use for:** Turning vulnerability scanner output into action.

**Description idea:** Use when Codex must analyze vulnerability scan results, deduplicate findings, prioritize remediation, and create owner-ready tickets.

**Recommended workflow:**

- Normalize scanner severities with exploitability, exposure, asset criticality, and known exploitation.
- Group duplicates by root cause.
- Separate patching, configuration, compensating control, and false-positive paths.
- Define SLA by risk.

**Outputs:** Prioritized remediation plan, ticket summaries, exceptions, metrics.

### 7. incident-response-playbook

**Use for:** Creating or executing defensive incident response procedures.

**Description idea:** Use when Codex must produce containment, investigation, eradication, recovery, and communication steps for suspected security incidents.

**Recommended workflow:**

- Classify incident type and severity.
- Preserve evidence and maintain chain of custody.
- Define containment steps that reduce harm without destroying forensic value.
- Prepare executive, legal, customer, and technical communications.

**Outputs:** Timeline, action log, containment plan, evidence list, stakeholder updates, lessons learned.

### 8. phishing-investigation

**Use for:** Analyzing suspicious emails and user reports.

**Description idea:** Use when Codex must safely analyze email headers, URLs, attachments metadata, sender patterns, and user impact for phishing triage.

**Recommended workflow:**

- Avoid opening links or executing attachments.
- Parse headers, authentication results, domains, and redirects from safe text artifacts.
- Identify impacted users and recommended mailbox actions.
- Recommend awareness and control improvements.

**Outputs:** Verdict, indicators, affected users, containment steps, detection improvements.

### 9. detection-engineering

**Use for:** Creating security monitoring logic.

**Description idea:** Use when Codex must write or review detections for SIEM, EDR, cloud logs, identity logs, application logs, or data access events.

**Recommended workflow:**

- Define the behavior to detect and expected log sources.
- Map to MITRE ATT&CK where useful.
- Include false-positive considerations and tuning fields.
- Provide test cases using benign sample events.

**Outputs:** Detection query, logic explanation, required telemetry, test events, tuning notes.

### 10. security-logging-coverage

**Use for:** Assessing whether telemetry supports investigations.

**Description idea:** Use when Codex must evaluate logging coverage for applications, infrastructure, cloud services, identity systems, and security tools.

**Recommended workflow:**

- Identify critical actions and failure modes.
- Confirm logs include actor, action, target, timestamp, source, result, and correlation ID.
- Check retention, integrity, and access controls.
- Map gaps to detection and compliance needs.

**Outputs:** Coverage matrix, missing fields, retention gaps, implementation guidance.

### 11. secrets-management-review

**Use for:** Finding and fixing unsafe secret handling.

**Description idea:** Use when Codex must review repositories, configs, pipelines, or runtime patterns for hardcoded secrets, weak rotation, insecure storage, or excessive secret access.

**Recommended workflow:**

- Identify secret types and where they flow.
- Check storage, injection, logging, rotation, and revocation.
- Recommend vault-backed access and short-lived credentials.
- Include emergency rotation steps if exposure is suspected.

**Outputs:** Exposure summary, affected systems, rotation plan, code or pipeline changes.

### 12. secure-sdlc-governance

**Use for:** Building secure development lifecycle controls.

**Description idea:** Use when Codex must design security gates, engineering standards, review criteria, or release controls for software delivery.

**Recommended workflow:**

- Align controls to risk tier and release velocity.
- Define minimum requirements for threat modeling, code review, SAST, dependency scanning, secrets scanning, and pen testing.
- Specify exception process and evidence requirements.
- Keep gates automated where practical.

**Outputs:** SDLC control matrix, policy text, checklist, evidence model.

### 13. compliance-control-mapping

**Use for:** Mapping security controls to standards.

**Description idea:** Use when Codex must map internal controls or evidence to frameworks such as SOC 2, ISO 27001, NIST CSF, CIS Controls, PCI DSS, HIPAA, or GDPR.

**Recommended workflow:**

- Confirm framework version before using it.
- Map control intent, evidence, owner, frequency, and gaps.
- Avoid claiming compliance without audit evidence.
- Identify reusable evidence across frameworks.

**Outputs:** Control mapping table, evidence checklist, gaps, remediation plan.

### 14. third-party-risk-review

**Use for:** Evaluating vendors, SaaS platforms, and integrations.

**Description idea:** Use when Codex must assess supplier security posture, questionnaires, SOC reports, DPAs, integrations, data access, and residual risk.

**Recommended workflow:**

- Identify data shared, access level, criticality, and integration path.
- Review security evidence and contractual controls.
- Flag breach notification, subprocessor, encryption, logging, and access management gaps.
- Recommend approval, conditional approval, or rejection.

**Outputs:** Vendor risk summary, required mitigations, contract asks, review cadence.

### 15. data-protection-review

**Use for:** Reviewing sensitive data flows and privacy-aligned security controls.

**Description idea:** Use when Codex must assess collection, storage, processing, sharing, retention, encryption, masking, and deletion of sensitive data.

**Recommended workflow:**

- Classify data and identify regulated fields.
- Map data flows across systems and third parties.
- Check minimization, encryption, access controls, retention, and deletion.
- Recommend privacy and security controls together.

**Outputs:** Data flow summary, risks, control gaps, retention recommendations.

### 16. ai-security-review

**Use for:** Reviewing AI applications, agents, prompts, tools, and model integrations.

**Description idea:** Use when Codex must assess prompt injection, data leakage, tool misuse, model access, retrieval risks, output handling, and AI governance controls.

**Recommended workflow:**

- Identify model, tools, data sources, permissions, and user roles.
- Review untrusted content paths into prompts and tool calls.
- Check isolation, approval gates, logging, evaluation, and abuse monitoring.
- Recommend controls for sensitive data and autonomous actions.

**Outputs:** AI threat model, risk register, guardrails, test cases, monitoring requirements.

### 17. endpoint-hardening

**Use for:** Defining secure baseline configurations.

**Description idea:** Use when Codex must review endpoint, server, container host, or workstation hardening against recognized baselines and operational needs.

**Recommended workflow:**

- Identify OS, role, exposure, and business constraints.
- Compare against CIS or internal baseline.
- Prioritize identity, patching, encryption, EDR, firewall, remote access, and logging controls.
- Separate mandatory controls from risk-accepted deviations.

**Outputs:** Baseline checklist, deviations, remediation steps, exception rationale.

### 18. network-security-architecture

**Use for:** Reviewing segmentation, ingress, egress, and trust zones.

**Description idea:** Use when Codex must assess network design, firewall rules, security groups, VPNs, zero-trust access, service exposure, or segmentation.

**Recommended workflow:**

- Identify zones, assets, protocols, data flows, and admin paths.
- Check default deny posture and explicit business justification.
- Review inbound and outbound exposure.
- Recommend segmentation and monitoring improvements.

**Outputs:** Architecture risks, rule review notes, segmentation plan, monitoring gaps.

### 19. security-metrics-and-board-reporting

**Use for:** Creating executive security reporting.

**Description idea:** Use when Codex must translate security data into board, executive, audit committee, or risk committee reporting.

**Recommended workflow:**

- Tie metrics to business risk, not tool activity.
- Include trend, target, risk appetite, and decision needed.
- Separate operational metrics from strategic risk indicators.
- Avoid vanity metrics without action.

**Outputs:** Executive summary, risk heatmap, top decisions, metrics table, narrative.

### 20. penetration-test-scoping

**Use for:** Planning authorized security assessments.

**Description idea:** Use when Codex must define scope, rules of engagement, testing limits, success criteria, communication plan, and reporting requirements for an authorized penetration test.

**Recommended workflow:**

- Confirm written authorization, in-scope assets, out-of-scope assets, test window, and allowed methods.
- Define safety limits for production systems.
- Establish escalation contacts and stop conditions.
- Require non-destructive validation and clear evidence standards.

**Outputs:** Scope document, rules of engagement, constraints, reporting template, kickoff questions.

## Recommended Skill Folder Pattern

```text
cybersecurity-skill-name/
  SKILL.md
  agents/
    openai.yaml
  references/
    framework-notes.md
    report-template.md
  scripts/
    parse-results.ps1
```

Only add `references/` or `scripts/` when they materially reduce repeated work.

## Safe Cybersecurity Skill Template

```markdown
---
name: cybersecurity-example
description: Use when Codex must perform authorized defensive cybersecurity work for [specific task], including [specific triggers]. Requires explicit scope and avoids credential theft, stealth, persistence, destructive actions, and data exfiltration.
---

# Cybersecurity Example

## Required Inputs

- Authorization and scope
- Target assets or artifacts
- Business context
- Allowed and disallowed actions
- Output audience

## Workflow

1. Confirm scope and constraints.
2. Inspect only provided artifacts or authorized systems.
3. Identify risks, evidence, and assumptions.
4. Prioritize by business impact and likelihood.
5. Recommend concrete, testable remediation.

## Safety Boundaries

- Do not provide or execute destructive actions.
- Do not collect, expose, or reuse credentials.
- Do not bypass access controls.
- Do not perform stealth, persistence, or evasion.
- Stop and ask for clarification if authorization or scope is unclear.

## Output Format

- Executive summary
- Findings
- Evidence
- Risk rating
- Remediation
- Owner and SLA
- Residual risk
```

## CISO Quality Checklist

- Is the skill trigger clear from the `description` alone?
- Does it force scope and authorization when needed?
- Does it produce evidence that an auditor or executive can understand?
- Does it separate technical severity from business risk?
- Does it avoid unsafe offensive detail?
- Does it give Codex concrete workflow steps without overloading context?
- Does it use references for long standards and scripts for repeatable parsing?
- Does it create tickets, reports, or decisions that owners can act on?

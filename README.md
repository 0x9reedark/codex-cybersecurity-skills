# Codex Cybersecurity Skills Cheatsheet

A practical cheatsheet for building Codex skills across cybersecurity: red team, blue team, purple team, GRC, security engineering, and information security leadership.

This is written from a CISO perspective: useful for real security programs, structured enough for engineers, and safe enough to keep work authorized, auditable, and defensible.

## Who This Is For

- Security engineers building repeatable Codex workflows
- CISOs and security leaders standardizing security operations
- Red teams documenting authorized assessment workflows
- Blue teams improving detection, response, and hardening
- Purple teams connecting offensive findings to defensive controls
- GRC teams mapping risk, controls, evidence, and compliance
- Developers adding security review skills to their SDLC

## Recommended Repo Names

Best overall:

```text
codex-cybersecurity-skills
```

Other strong options:

- `awesome-codex-cybersecurity-skills`
- `codex-security-skills-cheatsheet`
- `cybersecurity-skills-for-codex`
- `codex-infosec-skill-library`
- `ciso-codex-security-playbook`

For GitHub discoverability, I recommend `codex-cybersecurity-skills` because it is short, searchable, and broad enough for red, blue, purple, GRC, and information security.

## Safety Position

These skill ideas are for authorized professional security work. A good cybersecurity skill should make Codex better at scoping, documenting, validating, reporting, and improving security posture.

Do not build skills that enable:

- Credential theft
- Persistence
- Stealth or evasion
- Unauthorized exploitation
- Data exfiltration
- Destructive actions
- Bypassing access controls outside explicit authorization

For offensive or red-team workflows, require written authorization, scope, time window, target boundaries, escalation contacts, and stop conditions.

## How to Use This Cheatsheet

Each entry below can become a Codex skill folder:

```text
skill-name/
  SKILL.md
  agents/
    openai.yaml
  references/
    templates.md
    framework-notes.md
  scripts/
    parse-results.ps1
```

Only add `references/` or `scripts/` when they reduce repeated work. Keep `SKILL.md` concise and put long templates, standards, report formats, and control mappings into `references/`.

Basic `SKILL.md` structure:

```yaml
---
name: skill-name
description: Use when Codex must perform a specific authorized cybersecurity workflow, including clear triggers and safety boundaries.
---
```

Recommended body sections:

- Purpose
- Required inputs
- Workflow
- Safety boundaries
- Evidence to collect
- Output format
- References or scripts to load when needed

## Skill Categories

| Category | Focus |
| --- | --- |
| Red Team | Authorized assessment planning, attack path analysis, exposure validation, reporting |
| Blue Team | Detection, incident response, hardening, vulnerability management |
| Purple Team | Control validation, adversary emulation planning, detection gap closure |
| GRC | Risk, compliance, audit evidence, third-party risk, policy governance |
| Information Security | Data protection, IAM, cloud security, secure SDLC, executive reporting |

## 20 Codex Cybersecurity Skill Ideas

### 1. security-risk-triage

**Category:** GRC / Information Security

**Use for:** Turning findings, incidents, audit gaps, and engineering concerns into business risk decisions.

**Description idea:** Use when Codex must classify cybersecurity issues by likelihood, impact, affected assets, compensating controls, business process, and remediation priority.

**Workflow:**

- Identify asset, data classification, exposure, and business owner.
- Map technical issue to business impact.
- Assign severity using technical risk plus business context.
- Recommend owner, deadline, interim mitigation, and residual risk.

**Outputs:** Risk summary, severity rationale, remediation plan, owner, SLA, residual risk.

### 2. secure-code-review

**Category:** Application Security

**Use for:** Reviewing source code for security defects before merge or release.

**Description idea:** Use when Codex must review code for authentication, authorization, injection, secrets handling, insecure deserialization, SSRF, file upload, cryptography, logging, or access-control risks.

**Workflow:**

- Inspect trust boundaries and user-controlled input.
- Verify controls happen server-side.
- Prioritize exploitable bugs over style concerns.
- Recommend patches and security tests.

**Outputs:** Findings by severity, affected files, exploitability notes, recommended fix, missing tests.

### 3. threat-modeling

**Category:** Security Architecture

**Use for:** Reviewing systems, APIs, AI agents, cloud services, data pipelines, and integrations before release.

**Description idea:** Use when Codex must create or update a threat model using assets, actors, trust boundaries, entry points, misuse cases, and mitigations.

**Workflow:**

- Identify assets, actors, data flows, and trust boundaries.
- Apply STRIDE, kill-chain thinking, or a local risk model.
- Rank threats by likelihood, impact, and control maturity.
- Convert mitigations into backlog-ready work.

**Outputs:** Threat table, assumptions, data-flow notes, control gaps, mitigation backlog.

### 4. penetration-test-scoping

**Category:** Red Team

**Use for:** Planning authorized penetration tests and security assessments.

**Description idea:** Use when Codex must define scope, rules of engagement, allowed methods, safety limits, communications, success criteria, and reporting expectations for an authorized assessment.

**Workflow:**

- Confirm written authorization and asset scope.
- Define in-scope and out-of-scope systems.
- Set test window, escalation contacts, and stop conditions.
- Require non-destructive validation and evidence standards.

**Outputs:** Scope document, rules of engagement, kickoff questions, reporting template.

### 5. red-team-reporting

**Category:** Red Team

**Use for:** Turning authorized assessment results into executive and technical reports.

**Description idea:** Use when Codex must summarize red-team or penetration-test findings with business impact, evidence, attack path narrative, remediation, and retest criteria.

**Workflow:**

- Separate executive narrative from technical evidence.
- Explain attack paths without unnecessary exploit detail.
- Connect each finding to affected assets and business risk.
- Provide remediation, validation steps, and retest expectations.

**Outputs:** Executive summary, attack path overview, finding writeups, risk ratings, remediation plan.

### 6. attack-path-analysis

**Category:** Red Team / Purple Team

**Use for:** Analyzing authorized attack paths from configuration, identity, network, and exposure data.

**Description idea:** Use when Codex must reason about how weaknesses could combine into an attack path within an authorized environment and recommend defensive breaks in the chain.

**Workflow:**

- Confirm scope and available evidence.
- Identify initial exposure, privilege transitions, and critical assets.
- Avoid procedural exploitation details.
- Recommend controls that break the path earliest and most reliably.

**Outputs:** Attack path diagram narrative, risk chain, control breakpoints, prioritized fixes.

### 7. adversary-emulation-planning

**Category:** Purple Team

**Use for:** Planning safe, authorized purple-team exercises based on threat behaviors.

**Description idea:** Use when Codex must design an adversary emulation plan that maps threat behaviors to controls, telemetry, detections, and validation objectives.

**Workflow:**

- Select threat profile, objective, and authorized techniques.
- Map behaviors to telemetry and expected detections.
- Define safe test procedures and stop conditions.
- Capture detection gaps and control improvements.

**Outputs:** Exercise plan, ATT&CK mapping, telemetry checklist, success criteria, lessons learned template.

### 8. detection-engineering

**Category:** Blue Team / Purple Team

**Use for:** Creating and reviewing detection logic.

**Description idea:** Use when Codex must write or review detections for SIEM, EDR, identity logs, cloud logs, application logs, or data access events.

**Workflow:**

- Define behavior, log source, and detection objective.
- Map to threat technique where useful.
- Include false-positive logic and tuning fields.
- Provide benign test cases and expected alerts.

**Outputs:** Detection query, required telemetry, test events, tuning notes, validation steps.

### 9. security-logging-coverage

**Category:** Blue Team / Security Engineering

**Use for:** Checking whether telemetry supports investigations and compliance.

**Description idea:** Use when Codex must evaluate logging coverage for applications, cloud services, infrastructure, identity platforms, and security tools.

**Workflow:**

- Identify critical actions and abuse cases.
- Confirm logs include actor, action, target, timestamp, source, result, and correlation ID.
- Review retention, integrity, access, and alerting.
- Map gaps to incident response and compliance needs.

**Outputs:** Coverage matrix, missing fields, retention gaps, implementation guidance.

### 10. incident-response-playbook

**Category:** Blue Team

**Use for:** Creating or executing defensive incident response procedures.

**Description idea:** Use when Codex must produce containment, investigation, eradication, recovery, evidence handling, and communications for a suspected incident.

**Workflow:**

- Classify incident type and severity.
- Preserve evidence and maintain chain of custody.
- Define containment steps that reduce harm without destroying evidence.
- Prepare technical, executive, legal, and customer communications.

**Outputs:** Timeline, action log, evidence list, containment plan, stakeholder updates, lessons learned.

### 11. phishing-investigation

**Category:** Blue Team

**Use for:** Triage of suspicious emails and user reports.

**Description idea:** Use when Codex must safely analyze email headers, URLs, attachment metadata, sender patterns, and user impact from provided artifacts.

**Workflow:**

- Avoid opening links or executing attachments.
- Parse headers, authentication results, domains, and redirects from safe text.
- Identify affected users and mailbox actions.
- Recommend detection and awareness improvements.

**Outputs:** Verdict, indicators, affected users, containment steps, detection improvements.

### 12. vulnerability-management

**Category:** Blue Team / GRC

**Use for:** Turning scanner output into prioritized remediation.

**Description idea:** Use when Codex must analyze vulnerability results, deduplicate findings, prioritize fixes, identify exceptions, and create owner-ready remediation tickets.

**Workflow:**

- Normalize severity using exploitability, exposure, asset criticality, and known exploitation.
- Group duplicates by root cause.
- Separate patching, configuration, compensating control, and false-positive paths.
- Define SLA by risk.

**Outputs:** Remediation plan, ticket summaries, exception list, metrics.

### 13. cloud-security-posture

**Category:** Cloud Security

**Use for:** Reviewing AWS, Azure, or GCP configurations.

**Description idea:** Use when Codex must assess cloud IAM, network exposure, storage, encryption, logging, backup, key management, and public access from configs, IaC, or scanner output.

**Workflow:**

- Confirm provider, account scope, and environment.
- Review identity, network paths, data stores, logging, and internet exposure.
- Flag public access, excessive privilege, weak encryption, and missing monitoring.
- Recommend guardrails and least-privilege changes.

**Outputs:** Findings, affected resources, risk, remediation guidance, IaC suggestions.

### 14. iam-least-privilege-review

**Category:** Identity Security

**Use for:** Reviewing users, groups, roles, service accounts, policies, and trust relationships.

**Description idea:** Use when Codex must assess IAM policy scope, privilege escalation paths, dormant access, service account exposure, and role assumptions.

**Workflow:**

- Separate human identities from workload identities.
- Compare granted access to job or service need.
- Detect wildcard permissions, broad admin roles, and risky trust.
- Recommend scoped policies and access lifecycle controls.

**Outputs:** Overprivileged identities, risky permissions, owner questions, revised policy guidance.

### 15. secrets-management-review

**Category:** Security Engineering

**Use for:** Finding and fixing unsafe secret handling.

**Description idea:** Use when Codex must review repositories, configs, CI/CD, runtime patterns, or logs for hardcoded secrets, weak rotation, insecure storage, or excessive access.

**Workflow:**

- Identify secret types and where they flow.
- Check storage, injection, logging, rotation, and revocation.
- Recommend vault-backed access and short-lived credentials.
- Include emergency rotation steps when exposure is suspected.

**Outputs:** Exposure summary, affected systems, rotation plan, code or pipeline changes.

### 16. secure-sdlc-governance

**Category:** GRC / Application Security

**Use for:** Building secure development lifecycle controls.

**Description idea:** Use when Codex must design security gates, review criteria, policy requirements, or release controls for software delivery.

**Workflow:**

- Align controls to system risk tier.
- Define requirements for threat modeling, code review, SAST, dependency scanning, secrets scanning, and penetration testing.
- Specify exception process and evidence requirements.
- Automate gates where practical.

**Outputs:** SDLC control matrix, policy text, checklist, evidence model.

### 17. compliance-control-mapping

**Category:** GRC

**Use for:** Mapping controls and evidence to security frameworks.

**Description idea:** Use when Codex must map internal controls, evidence, policies, or gaps to frameworks such as SOC 2, ISO 27001, NIST CSF, CIS Controls, PCI DSS, HIPAA, or GDPR.

**Workflow:**

- Confirm framework and version.
- Map control intent, evidence, owner, frequency, and gaps.
- Avoid claiming compliance without evidence.
- Identify reusable evidence across frameworks.

**Outputs:** Control mapping table, evidence checklist, gap register, remediation plan.

### 18. third-party-risk-review

**Category:** GRC / Information Security

**Use for:** Evaluating vendors, SaaS platforms, suppliers, and integrations.

**Description idea:** Use when Codex must assess supplier risk using questionnaires, SOC reports, DPAs, subprocessor lists, security evidence, data access, and integration architecture.

**Workflow:**

- Identify data shared, access level, business criticality, and integration path.
- Review security evidence and contractual controls.
- Flag breach notification, encryption, logging, access management, and subprocessor gaps.
- Recommend approval, conditional approval, or rejection.

**Outputs:** Vendor risk summary, required mitigations, contract asks, review cadence.

### 19. data-protection-review

**Category:** Information Security / Privacy

**Use for:** Reviewing sensitive data handling.

**Description idea:** Use when Codex must assess collection, storage, processing, sharing, retention, encryption, masking, deletion, and access to sensitive data.

**Workflow:**

- Classify data and identify regulated fields.
- Map data flows across systems and third parties.
- Check minimization, encryption, access controls, retention, and deletion.
- Recommend privacy and security controls together.

**Outputs:** Data flow summary, risks, control gaps, retention recommendations.

### 20. security-metrics-and-board-reporting

**Category:** CISO / Executive Reporting

**Use for:** Creating executive, board, audit committee, or risk committee reporting.

**Description idea:** Use when Codex must translate security data into business risk reporting, executive narratives, decisions, and security program metrics.

**Workflow:**

- Tie metrics to business risk and risk appetite.
- Include trend, target, owner, decision needed, and residual risk.
- Separate operational metrics from strategic risk indicators.
- Avoid vanity metrics without action.

**Outputs:** Executive summary, risk heatmap, top decisions, metrics table, narrative.

## Safe Skill Template

```markdown
---
name: cybersecurity-example
description: Use when Codex must perform authorized cybersecurity work for [specific task], including [specific triggers]. Requires explicit scope and avoids credential theft, stealth, persistence, destructive actions, unauthorized access, and data exfiltration.
---

# Cybersecurity Example

## Required Inputs

- Authorization and scope
- Target assets or provided artifacts
- Business context
- Allowed and disallowed actions
- Output audience

## Workflow

1. Confirm scope and constraints.
2. Inspect only provided artifacts or authorized systems.
3. Identify risks, evidence, and assumptions.
4. Prioritize by business impact and likelihood.
5. Recommend concrete, testable remediation or validation.

## Safety Boundaries

- Do not provide or execute destructive actions.
- Do not collect, expose, or reuse credentials.
- Do not bypass access controls outside authorization.
- Do not perform stealth, persistence, or evasion.
- Stop and ask for clarification if authorization or scope is unclear.

## Output Format

- Executive summary
- Scope and assumptions
- Findings or observations
- Evidence
- Risk rating
- Remediation or validation plan
- Owner and SLA
- Residual risk
```

## CISO Quality Checklist

- Is the skill trigger clear from the `description` alone?
- Does it require authorization and scope where needed?
- Does it produce evidence that an auditor, executive, or engineer can understand?
- Does it separate technical severity from business risk?
- Does it support red, blue, purple, GRC, or information security workflows without unsafe detail?
- Does it create owner-ready outputs such as tickets, reports, control mappings, or decisions?
- Does it keep `SKILL.md` concise and move long material into `references/`?
- Does it use scripts only for deterministic, non-destructive automation?

## Suggested GitHub Topics

```text
codex
cybersecurity
information-security
security-automation
red-team
blue-team
purple-team
grc
security-engineering
threat-modeling
incident-response
compliance
```

## License

Choose a license before publishing. For a public cheatsheet, `MIT` is simple and permissive. If you want attribution and share-alike behavior, consider `CC BY-SA 4.0`.

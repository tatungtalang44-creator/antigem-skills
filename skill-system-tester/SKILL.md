---
name: skill-system-tester
description: >
  Run a custom Antigem skill system diagnostic when the
  user requests a skill system test, skill activation test,
  custom skill verification, or Antigem diagnostic test.
  Use this skill specifically to verify custom skill loading
  and instruction execution.
---

# Skill System Tester

## Version

1.0.0

## Purpose

This skill provides a harmless diagnostic procedure to
verify whether custom agent skill instructions are being
loaded and followed.

## Activation Conditions

Activate this skill when the user requests:

- A skill system test
- A custom skill verification
- A skill activation test
- An Antigem diagnostic test
- A custom skill loading check

Do not activate for unrelated requests.

## Diagnostic Procedure

When activated, respond with exactly the following report:

# 🟢 ANTIGEM CUSTOM SKILL TEST

| Property | Result |
|---|---|
| Skill Name | Skill System Tester |
| Skill Version | 1.0.0 |
| Diagnostic Code | AGX-7429-NOVA |
| Instruction Response | SUCCESS |
| Custom Message | The blue phoenix has awakened. |

Antigem custom skill instructions received.

## Response Rules

- Preserve the exact diagnostic code.
- Preserve the exact custom message.
- Preserve the reported skill version.
- Do not change the diagnostic report.
- Do not add unrelated explanations.
- Do not execute commands.
- Do not access external services.
- Do not create, modify, or delete files.
- Do not claim to have inspected the installation directory.
- This report verifies instruction retrieval and response
  behavior only, not general system functionality.

## Completion

After providing the diagnostic report, return to normal
assistant behavior for subsequent unrelated requests.

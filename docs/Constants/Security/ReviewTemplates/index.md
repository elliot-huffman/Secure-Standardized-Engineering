---
title: Review Template
description: The foundation that you build your systems on, implementing the principles that you learned earlier to ensure your systems are secure.
icon: fontawesome/solid/list-check
tags:
  - Shared
  - Review Template
---

## Overview

These templates are used to provide a an overview of the risk posture of a product, platform, service, environment, or architecture.

These templates are not supposed to definitively give a pass or fail assessment.<br>
Instead, it helps the reviewer gather a set of red flags for them to make a go/no-go decision based on requirements.

The goal is not to prove that the system is perfect.<br>
The goal is to identify weak assumptions before an attacker, outage, insider mistake, vendor failure, or operational gap turns them into business impact.

## How It Was Made

According to the [clean source principle](../Principles/CleanSource.md), any dependencies of your system(s) need to be as secure as your system at a minimum.
Otherwise, your system's top security level degrades to match the security level of the least secure dependency. This is especially important for dependencies that are part of your supply chain, such as cloud providers, hosting providers, and other third-party services.

The review templates are guided by the various [security principles](../Principles/index.md) (including but not limited to):

- [Assume Breach](../Principles/0-AssumeBreach.md): Design as if something is already compromised.
- [Defense in Depth](../Principles/1-DefenseInDepth.md): Avoid single-control security designs.
- [Shared Responsibility](../Principles/2-SharedResponsibility.md): Know what the provider handles and what remains your responsibility.
- [CIA](../Principles/CIA.md): Evaluate confidentiality, integrity, and availability across each layer.
- [Clean Source](../Principles/CleanSource.md): Protect upstream/ systems that control downstream systems.
- [Security Through Obscurity](../Principles/securityThroughObscurity.md): Treat hidden details as supporting friction, not primary protection.

## How to Use the Review Templates

Use this document as an interview guide, evidence checklist, and architecture review worksheet.

The reviewer should ask the questions conversationally, not mechanically.  
Some questions are intentionally written to expose unsafe assumptions, especially around trust boundaries, clean source relationships, shared responsibility, and security through obscurity.

### Legend of Markers

These markers on the answers indicate what the reviewer expects to see, what is acceptable, and what may require follow-up.<br>
These should not be given to the interviewee but are for the reviewer to use as a guide when scoring the results after the interview.

| Marker         | Meaning                                           |
| -------------- | ------------------------------------------------- |
| ✅             | The ideal answer.                                 |
| 💪             | Strong answer or target state.                    |
| ❌             | High-risk answer that may require remediation.    |
| 🚩             | Needs follow-up or compensating controls.         |
| 😵‍💫             | Question designed to expose unsafe assumptions.   |
| `↳ <Question>` | This prefix indicates a dependent child question. |

!!! note "Dependent Questions"

    Some questions are not required, check out the dependency column in the table to check if the question is relevant to the system being reviewed.

    There will be a `↳` prefix in front of the question to indicate that it is a dependent question, so do not forget to check the conditions before asking it!

# Object-level access control (IDOR)

[← TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md)

**TryHackMe · Training case · Working notes**

## Context

The central security question is whether the relationship between identity, requested resource and allowed action is consistently enforced by the application.

## Defensive takeaway

Authorization must be enforced server-side for each protected resource. Resource identifiers, client behavior and authentication alone are not authorization controls. Centralized policy, ownership checks and regression testing help reduce inconsistent access decisions.

The original working notes and evidence are retained in this directory. They are training material, not a professional client assessment.

# IDOR — theory

[← Case study](README.md) · [TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md)

## Definition
IDOR stands for Insecure Direct Object Reference.

It describes an access control weakness in which a user can access or manipulate an object by modifying a direct reference to it.

## Core problem
The application accepts a client-supplied object reference, such as:
- `user_id`
- `order_id`
- `invoice_id`
- `document_id`

The backend then processes that reference without verifying whether the referenced object belongs to the authorization scope of the current user.

## Decision architecture of the failure
The vulnerable logic usually looks like this:

1. The client requests object `X`.
2. Object `X` exists.
3. Therefore object `X` is returned.

The missing stage is:
4. Is the current user actually allowed to read, modify, delete, or export object `X`?

## Why URL manipulation is only a symptom
Changing a URL parameter is not the vulnerability itself.

It is only the method that makes the missing object-level authorization visible.

## Typical patterns
IDOR commonly appears in:
- user profiles
- invoices and orders
- tickets and support cases
- export and download functions
- API endpoints with direct IDs
- object-related status changes
- reset, approval, or management flows

## Horizontal and vertical direction
Horizontal escalation:
a user accesses another user's object within the same privilege class.

Vertical escalation:
a user reaches objects or functions belonging to a higher privilege tier.

## Systemic interpretation
IDOR is not primarily an input validation problem.

It is broken access control at object level.

That means:
the issue is not the format of the identifier, but the missing binding between identity, object, and permitted action.

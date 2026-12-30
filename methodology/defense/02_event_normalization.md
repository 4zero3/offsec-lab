# Event normalization

[← Methodology](../README_operational_logic.md) · [Portfolio](../../README.md)

Different telemetry sources describe events in different formats. Normalization preserves the meaning and provenance of evidence while making fields comparable.

## Quality criteria

- Keep original event identifiers and timestamps.
- Normalize common fields such as event time, source, identity and outcome.
- Record missing or uncertain fields rather than inventing values.
- Preserve the original event for review.

## Review standard

Document the source, limitations and validation status; a proposed improvement is not a completed retest.

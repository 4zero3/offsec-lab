# Address consistency failure — defense identification

[← Case study](README.md) · [Portfolio](../../../README.md)

## Failed control
> authoritative server-side enforcement of one coherent address state across workflow transitions

Break between:
- input validation
- backend mutation  
- preview generation
- persistence

## Defensive weakness
1. **Fragmented Authority**: UI vs. backend standards differ
2. **No Final Revalidation**: preview survives completion
3. **Object Not Unified**: components evaluated separately
4. **Persistence Trusts Upstream**: no independent check

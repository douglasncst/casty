## Summary

## Motivation

## Tests

Commands run and their results:

## Security impact

Does this change auth, token/credential handling, local state permissions,
Supabase access, patient data privacy or clinical safety? If so, describe it.
If not, say "None".

## Breaking changes

## Checklist

- [ ] Tests added or updated for the behavior that changed
- [ ] No secrets, tokens, or real user data in the diff
- [ ] Docs updated if behavior or setup changed

For `cli/` changes:

- [ ] `npm run typecheck`, `npm test`, and `npm run build` pass locally

For `dev/` (xray-mouth) changes:

- [ ] `ruff check .` and `pytest` pass
- [ ] Only synthetic or properly licensed data is included

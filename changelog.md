# Changelog

## 0.0.5 (2026-12-07)

### Fixes
- Merge `enabled`/`description` from the created `cato_tls_rule` into `rules_data`. Both
  are Optional+Computed in the move-rule schema and the provider writes the live API value
  post-apply, which otherwise produced a "was null, but now ..." inconsistent-result on apply.

## 0.0.4 (2026-12-01)

### Changes
- Require the Cato provider `>= 2.0.1` (was `>= 2.0.0`).

## 0.0.3 (2026-11-24)

- Require the Cato provider `>= 2.0.0` (now GA on the Terraform Registry).
- README: replaced the early-access/beta provider notice with a GA notice.

## 0.0.2 (2026-11-04)

- Added `allow_empty_policy` safety guard — planning fails when the policy
  JSON contains 0 rules unless explicitly allowed, protecting against
  truncated or wrong-tenant exports mass-destroying a live policy.
- README: brownfield import documentation now covers two options — native
  Terraform `import` blocks (recommended, declarative/previewable) and the
  `catocli import tls_rules_to_tf` imperative alternative.

## 0.0.1 (2025-10-30)

- Initial Release
# Changelog

## 0.2.0 (2026-12-16)

### Features
- Added brownfield adoption: new `import_from_ids` input (bool, default `false`). When `true`, this module's sections and rules are IMPORTED from their existing Cato ids (read from the export) instead of created, so a tenant that already holds these objects can be adopted. Requires Terraform >= 1.16.0.

### Fixes
- Preserve the export's real "Default Section" `section_id` so it is adopted on import instead of recreated — the synthesized default-section placeholder no longer clobbers it (fixes `sectionNameAlreadyExists` on apply against a tenant that already has the default section).

## 0.1.1 (2026-12-15)

### Fixes
- Fixed move-rule section resolution: main-policy/sectionless rules (`section_name ""`)
  now resolve to a synthesized default section instead of erroring "section not found".

## 0.1.0 (2026-12-15)

### Breaking Changes
- BREAKING: renamed input `section_to_start_after_id` → `section_id_to_start_after` (provider argument unchanged).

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
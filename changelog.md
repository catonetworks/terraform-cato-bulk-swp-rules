# Changelog

## 0.0.3 (2026-12-01)

### Fixes
- Align the bulk move resource with the published Cato provider: renamed
  `cato_bulk_swp_move_rule` to `cato_bulk_site_web_proxy_move_rule` — the type
  registered by provider `>= 2.0.1`. The abbreviated name was never published,
  so `terraform plan` failed with "provider does not support resource type".
- Require the Cato provider `>= 2.0.1` (was `>= 2.0.0`; the renamed resources
  are not registered in 2.0.0).

## 0.0.2 (2026-11-24)

### Changes
- Require the Cato provider `>= 2.0.0` (now GA on the Terraform Registry).
- README: replaced the early-access/beta provider notice with a GA notice.

## 0.0.1 (2026-11-04)

### Features
- Initial release: bulk management of Site Web Proxy (siteWebProxy)
  sections from a catocli JSON export, with name-keyed state addressing.
  Rule-level HCL (`cato_site_web_proxy_rule`) is present in the module but
  held back — the resource isn't yet supported pending an upstream
  provider/API fix, so this release manages sections only.
- Added `allow_empty_policy` safety guard — planning fails when the policy
  JSON contains 0 rules unless explicitly allowed, protecting against
  truncated or wrong-tenant exports mass-destroying a live policy.
- README: brownfield import documentation covers two options — native
  Terraform `import` blocks (recommended, declarative/previewable) and the
  `catocli import swp_rules_to_tf` imperative alternative.

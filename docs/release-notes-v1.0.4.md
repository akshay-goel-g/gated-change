# gated-change 1.0.4

A plugin-only patch release. The kit is unchanged from 1.0.3.

## Fixed

- **The install and update skills pin the kit download to a full commit hash** (the 1.0.3 kit) and check it after fetching. Before, they cloned a tag, which can be moved after review. The `GATED_CHANGE_REF` and `GATED_CHANGE_REPO` overrides are gone.
- **`plugin.json` no longer carries `privacyPolicyUrl`**, which Claude Code ignores. The policy stays in `PRIVACY.md`.

## Action required

None.

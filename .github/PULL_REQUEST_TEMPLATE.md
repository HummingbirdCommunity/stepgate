## Summary

<!-- Briefly describe what this PR changes and why. -->

## Verification

- [ ] `python3 scripts/build-codex.py --check`
- [ ] `python3 -m unittest discover -s tests -v`
- [ ] Tested the changed workflow/behavior directly (describe below)

<!-- Note any manual verification or host-specific checks performed. -->

## Checklist

- [ ] Canonical workflow changes were made in `plugins/stepgate/commands/*.md` (if applicable)
- [ ] Regenerated derived skills with `python3 scripts/build-codex.py` (if command metadata changed)
- [ ] Updated `README.md` (if user-facing behavior changed)

<!--
Pull requests that do not follow this template will be returned before review.
"Fixed the bug", "see issue" or "works on my machine" are not descriptions.
The issue submitter must test and validate the patch before it is merged.
-->

## Linked issue
Fixes #<issue number>

## Summary
<What changed and why, in 2-5 lines.>

## Type of change
- [ ] Bug fix
- [ ] Feature (agreed in the linked issue)
- [ ] Refactoring / maintenance
- [ ] Documentation

## Testing instructions
1. <Starting state: Moodle/plugin version, settings, role, data>
2. <Steps the reviewer follows>
3. <Expected result>

## Screenshots / API evidence
<UI: before and after. API: request sent, response before and after. Never paste a real token; use `<TOKEN>`.>

## Upgrade notes
<Database changes, new settings, capabilities or breaking changes. "None" if none.>

## Checklist
- [ ] Targets the branch named in the issue
- [ ] Follows Moodle coding style (phpcs / ESLint pass)
- [ ] PHPUnit and/or Behat tests added or updated
- [ ] All CI checks pass
- [ ] Language strings used for all user-facing text
- [ ] version.php not changed
- [ ] No secrets or customer data
- [ ] The issue submitter has been asked to validate the patch

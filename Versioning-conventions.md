## Introduction

When you work on the project always checkout from the ***development*** branch or in specific circumstances like doing a ***hotfix*** check out from the *master* branch. Never work on the ***development*** or ***master*** branch directly!

## Naming Branches

Please name your branches in the format `<type>[-ticketnr]/<initials>/<branch-name>`

where `<type>` can be one of

- feature
- bugfix
- hotfix
- setup
- update
- upgrade
- refactoring
- removal

and `<initials>` is comprised of the first letter of your first name and the first two letters of your last name (e.g. Matthias Bräuer -> mbr). The ticket number is optional, but include it if the branch addresses a ticket. Avoid verbs in branch names. Examples:

- `feature-128/mbr/paypal-plus-integration`
- `bugfix-58/mbr/entity-fixes`
- `update/mbr/node-dependencies`

If you don't need the branch after merging, delete it.

## Naming Commits
All commits must be named in the format `[ticketnr:] <verb> ...`

where `<verb>` can be one of

- Add
- Create
- Enable
- Fix
- Move
- Change
- Update
- Upgrade
- Replace
- Refactor
- Remove
- Merge
- Exclude

The ticket number is optional again. Examples:

- *128: Add paypal plus dialog*
- *58: Fix abstract entity and factory methods*
- *Refactor REST API for comment creation*
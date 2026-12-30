# Governance

How decisions are made in the repositories of the Synesis project. The aim is that work does not wait for one person, except where the language itself, or the terms under which it is offered, would change.

## Roles

- **Language decider:** Dr. Christian De Britto ([@debritto](https://github.com/debritto)).
- **Core maintainers:** the members of the `core-maintainers` team, today [@debritto](https://github.com/debritto) and [@Dlaranjo](https://github.com/Dlaranjo).

## Who decides what

| Change | Who decides |
|---|---|
| The language: grammar, Synesis Enhancement Proposals (SEPs), diagnostic codes | The language decider |
| Licence and Contributor License Agreement (CLA) | The language decider |
| Everything else: fixes, features of the tools, output, dependencies, tests, documentation, CI | Any core maintainer |
| Releases | Any core maintainer |

A core maintainer may merge their own pull request. No approval is needed, and asking for a review is always welcome.

A change to what a valid Synesis project means is a change to the language even when it does not touch the grammar, for example a new rule in the validator. When in doubt, ask in the pull request.

## Merging

- Changes reach `main` through a pull request, with CI passing.
- A macOS job that never got a runner does not hold a merge. One that ran and failed does.
- `CODEOWNERS` in each repository lists the files that need the language decider's approval.

## Releasing

- The version, the CHANGELOG and the versions pinned in other packages agree before the tag is pushed.
- A version on PyPI cannot be replaced, only followed by another one.
- When a SEP sets the order in which packages are released, that order holds. For SEP-0004, the `synesis-coder` that reads ITEM labels is released before the `synesis` that accepts them.

## Changing this document

By pull request, approved by the language decider.

# GitHub baseline

The settings I apply to my GitHub organizations and repositories. [`baseline.json`](baseline.json) is the definition. My command line tool `gh-baseline` reads it from `main` on every run, reports repositories that deviate and applies the baseline on request.

## What it sets and why

| Section | Applies to | Purpose |
| --- | --- | --- |
| `rulesets` | Public repositories | `baseline-all-branches`: signed commits on every branch except `chatgpt/*`. `baseline-default-branch`: the default branch only changes through pull requests, without force pushes or deletion. Forks do not require signatures because upstream commits are often unsigned, so they only get the second one. |
| `merge_settings` | All repositories | Merge commits and squash with GitHub's default commit texts. Rebase is off because GitHub cannot sign rebased commits. Branches are deleted after their pull request is merged. |
| `security_configurations` | Organization repositories | Public: Dependabot, code scanning, secret scanning, push protection and private vulnerability reporting. Private: the features that are free of charge. |
| `user_repositories` | Repositories of a user account | The same idea per repository, because user accounts have no code security configurations. |
| `organization` | Organizations | No default access for members and restricted repository creation. Actions are limited to GitHub and verified creators with a read-only token, fork pull requests need approval, and self-hosted runners are off at repository level. |
| `manual_checklist` | Organizations | Settings that the REST API does not offer. They are set by hand. |

## Notes on single values

- `pull_request_bypass` is `own_account` or `none`. `own_account` lets only my own account merge unsigned commits, and only through a pull request. The tool knows the account.
- `chatgpt/*` covers one level: `chatgpt/topic` is exempt from signatures, `chatgpt/topic/part` is not.
- `pull_request` needs no approvals, because I work alone and nobody can approve their own pull request. It has no exceptions, also not for admins.
- `rulesets` are applied in this order, so a rule that moves to another ruleset is never missing in between.
- `advanced_security` has to be `enabled` in the public configuration as soon as it includes code or secret scanning. It is free for public repositories.
- `code_scanning_options.allow_advanced` lets repositories with their own CodeQL workflow keep it.
- With `advanced_security` disabled, GitHub rejects the private configuration unless every feature that depends on it is `disabled` as well. `not_set` leaves a repository's own setting alone.

## Changing the baseline

Change `baseline.json` in a pull request. Values take effect with the next run after the merge, so `main` is always the current baseline. `format_version` only changes when the structure of the file changes. The tool stops if it does not know the version or finds missing or unknown fields.

The file contains general rules only. Exceptions for single repositories, account names and check results do not belong here.

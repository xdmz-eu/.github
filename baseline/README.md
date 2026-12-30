# GitHub baseline

The settings I apply to my GitHub organizations and repositories. [`baseline.json`](baseline.json) is the definition. My command line tool `gh-baseline` reads it from `main` on every run, reports repositories that deviate and applies the baseline on request.

## Sections

| Section | Applies to |
| --- | --- |
| `rulesets` | Public repositories, applied in the listed order |
| `merge_settings` | All repositories |
| `security_configurations` | Organization repositories |
| `user_repositories` | Repositories of a user account |
| `organization` | Organizations |
| `manual_checklist` | Organizations. The REST API does not offer these settings, so they are set by hand. |

## Values

- `not_for_forks` lists the rules of a ruleset that forks do not get.
- `pull_request_bypass` is `own_account` or `none`. The tool knows the account.
- `chatgpt/*` covers one level: `chatgpt/topic` matches, `chatgpt/topic/part` does not.
- `advanced_security` has to be `enabled` as soon as a configuration includes code or secret scanning. If it is `disabled`, GitHub requires every feature that depends on it to be `disabled` as well.
- `not_set` leaves a repository's own setting alone.

## Changing the baseline

Change `baseline.json` in a pull request. Values take effect with the next run after the merge. `format_version` only changes when the structure of the file changes. The tool stops if it does not know the version or finds missing or unknown fields.

The file contains general rules only. Exceptions for single repositories, account names and check results do not belong here.

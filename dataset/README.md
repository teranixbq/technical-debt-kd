# Multi-source SATD dataset

Source: [Li et al., SATD from Different Sources](https://github.com/yikun-li/satd-different-sources-data/tree/df412d88c12c42164dc7574389070f7ef2cc1d12), pinned to commit `df412d88c12c42164dc7574389070f7ef2cc1d12`. The CSVs are unchanged from upstream.

| File | Artifact | Raw rows |
|---|---|---:|
| [`satd-dataset-code_comments.csv`](satd-dataset-code_comments.csv) | Code comments | 62,275 |
| [`satd-dataset-commit_messages.csv`](satd-dataset-commit_messages.csv) | Commit messages | 5,000 |
| [`satd-dataset-issues.csv`](satd-dataset-issues.csv) | Issue sections | 23,180 |
| [`satd-dataset-pull_requests.csv`](satd-dataset-pull_requests.csv) | Pull request sections | 5,000 |
| | **Total** | **95,455** |

Preprocessing retains 71,456 rows across five classes: `non_debt`, `code/design_debt`, `requirement_debt`, `documentation_debt`, and `test_debt`. The raw CSVs do not contain train, validation, or test assignments.

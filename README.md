# hardware/mainline/qcom

Shared mainline Qualcomm components for Android.

## Upstreams

- `hexagonrpc`, `pd-mapper`, `pil-squasher`, `qrtr`, `rmtfs`, `tqftpserv`: https://github.com/linux-msm

`qrtr` also exports `struct qmi_header`, `qril_qmi_get_header()`, and
signed QMI integer types for the aospm qril stack. Existing QRTR users
keep the unprefixed API.

## Rules for maintaining components tracking its upstream

- Changes that are not specific to our mainline Android device trees should be
  submitted to the upstream instead of getting applied in this fork.
- Manage the components with `git subtree`, instead of `git submodule`.

## Merging linux-msm upstream

Each tracked component is a subtree whose upstream lives on
https://github.com/linux-msm. This repository keeps those upstreams as
remotes named `component-<directory>`.

| Directory | Remote | Branch |
|-----------|--------|--------|
| `hexagonrpc` | `component-hexagonrpc` | `main` |
| `pd-mapper` | `component-pd-mapper` | `master` |
| `pil-squasher` | `component-pil-squasher` | `master` |
| `qrtr` | `component-qrtr` | `master` |
| `rmtfs` | `component-rmtfs` | `master` |
| `tqftpserv` | `component-tqftpserv` | `master` |

If a remote is missing:

```
git remote add component-qrtr https://github.com/linux-msm/qrtr.git
```

Work on a clean tree. Fetch every component remote, then merge one
directory at a time.

```
git fetch --prune component-qrtr
git rev-parse component-qrtr/master
```

Skip a component when that commit is already the second parent of its
latest subtree merge on this branch. Those merge commits are titled
`Merge commit '<hash>' into <branch>`.

Otherwise merge the fetched commit, not the branch name, so the merge
commit keeps the upstream hash:

```
git subtree merge --prefix=qrtr <commit>
```

If the merge stops on a conflict caused by a local commit, abort it,
revert the local commits that touch the conflicting files, and merge
again:

```
git merge --abort
git revert <local-commit>
git subtree merge --prefix=qrtr <commit>
```

After a successful merge, reapply those local commits when the Android
tree still needs them. Drop a reapply when upstream already contains the
same change. Adapt the patch when the surrounding upstream code moved.

Then compare the subtree with the merged upstream commit. Remaining
differences should be the intentional Android patches:

```
git diff <commit> HEAD:qrtr
```

If upstream renamed or removed sources, update that component's
`Android.bp` so it still lists files that exist.

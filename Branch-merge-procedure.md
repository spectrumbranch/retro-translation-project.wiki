## Merging topic branches into main

### Application and library tests

`$ pytest`

The tests must pass successfully.

### Image data set tests

`$ pytest test/test_jp.py`

These tests are distinct from the tests above. The results must be identical both when run from a local WSL installation, as well as when run over SSH from a remote machine.

This is the expected output as of [181ede9](https://github.com/spectrumbranch/mortar/commit/181ede92f05d03ea50c54b6569409a5394294470):

`========== 106 failed, 9 passed, 131 skipped in 106.65s (0:01:46) ==========`

### nox

```
$ nox

nox > Session tests was successful.
nox > Ran multiple sessions:
nox > * lint: success
nox > * typing: success
nox > * tests: success
```

All sessions must show a `success` result.

### Manual user interface tests

#### mortess

##### WSL

`mortess "/mnt/c/Users/ChillRuns/share/mortar/python-project/test/data/mort/capture_00.png" || echo FAIL`

##### SSH

`mortess test/data/mort/capture_00.png || echo FAIL`

The program must run without error and the text `FAIL` must not be shown after its output.

#### mortar-cli

Make sure the application is working by running at least one image example and at least one pipeline example.

```
$ mortar-cli mortar/examples/image/gray.py
$ mortar-cli mortar/examples/pipeline/basic.py
```

In each case, the script must complete without error and must open an image viewer with the resulting image.

### Documentation

A public identifier is one that is not prefixed with `_`. Docstrings must be in place for all public identifiers outside of function/local scope.

### git merge

#### Squash related commits

Squash multiple commits that achieve the same functional change into a single commit. For example, if a commit is a small fix or correction to a previous commit, squash the second commit into the first.

#### Final rebase and merge

Rebase the branch onto the `main` branch to preserve a linear commit history.
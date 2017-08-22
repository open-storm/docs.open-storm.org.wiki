To merge the latest changes from the public repo `perfect-cell` into the private repo `perfect-cell-internal`, use the following commands:

```
git clone https://github.com/kLabUM/perfect-cell-internal.git
cd perfect-cell-internal
git remote add public https://github.com/open-storm/perfect-cell.git
git pull public master # Creates a merge commit
git push origin master
```

If there are conflicts, you may have to perform a manual merge after the `pull` step.

Ensure that the private version of `config.h` is not overwritten (normally, this should not happen because `config.h` is not tracked). In any case, check that the write endpoint is still listed as `data.open-storm.org`, and that the authentication info is correct.
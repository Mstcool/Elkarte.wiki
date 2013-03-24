This is a small collection of git tips and questions/answers you may find useful.

* Apply a commit from a different repository (with no common commits)

```bash
git --git-dir=../some_other_repo/.git format-patch -k -1 --stdout <commit SHA>| git am -3 -k
```

* subtree-merge tip: how to import another repository in a subdirectory of your repo.

https://help.github.com/articles/working-with-subtree-merge


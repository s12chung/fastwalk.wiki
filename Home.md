The official faster walk implementation, which might be in Go 2.0. See https://github.com/golang/go/issues/16399.

Right now it's [internal](https://stackoverflow.com/questions/41060764/golang-disable-use-of-internal-package-not-allowed), but I don't want to learn another person's API, so I extracted it.

Here's the update script as `update.sh v1.0.the_next_number`:

```bash
#!/bin/bash

git checkout master
git remote add upstream git@github.com:golang/tools.git
git fetch upstream
git reset --hard upstream/master

git checkout master
find . -type d -depth 1 -not -path './.git' -not  -path './internal' -exec rm -rf '{}' \;
find . -type f -depth 1 -not -path './update.sh' -delete
find . -type f -not -path './.git/**' -not -path './update.sh' -exec git mv '{}' . \;
rm -rf ./internal
git commit -a -m "Cleanup upstream with update.sh"
git tag $1
git push --tags
```

Feel free to create an issue to update, as PRs probably don't work with tags and having my own branch can be a bit messy.
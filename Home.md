Here's the update script as `update.sh v1.0.the_next_number`:

```bash
git checkout master
git remote add upstream git@github.com:golang/tools.git
git fetch upstream
git merge upstream/master

git checkout --detach master
find . -type d -depth 1 -not -path './.git' -not  -path './internal' -exec rm -rf '{}' \;
find . -type f -depth 1 -not -path './update.sh' -delete
find . -type f -not -path './.git/**' -not -path './update.sh' -exec git mv '{}' . \;
rm -rf ./internal
git commit -a -m "Cleanup upstream with update.sh"
git tag $1
git push --tags
```

Feel free to create an issue to update, as PRs probably don't work with tags and having my own branch can be a bit messy.
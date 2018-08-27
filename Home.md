Here's the update script as `update.sh`:

```bash
find . -type d -depth 1 -not -path './.git' -not  -path './internal' -exec rm -rf '{}' \;
find . -type f -depth 1 -not -path './update.sh' -delete
find . -type f -not -path './.git/**' -not -path './update.sh' -exec git mv '{}' . \;
rm -rf ./internal
git commit -a -m "Cleanup upstream with update.sh"
git push origin master
```

Feel free to make a PR for upstream changes.
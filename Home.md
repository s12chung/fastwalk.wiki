Here's the update script as `update.sh`:

```bash
find . -type d -depth 1 -not -path './.git' -not  -path './internal' -print0 | xargs -0 rm -rf --
find . -type f -depth 1 -not -path './update.sh' -print0 | xargs -0 rm --

```

Feel free to make a PR for upstream changes.
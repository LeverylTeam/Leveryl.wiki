### To sync your local Repository to the remote one, Use these two commands:
```
git fetch origin && git reset --hard origin

```
### To revert the last commit (only one commit):
```
git revert HEAD
```

### To revert multiple commits:
Example:
    Reverting 3 Commits after Commit: 45f4085
```
git reset --hard 45f4085
git reset --soft @{1}
git commit -m "Revert"
```

### Sync ```foo``` branch to ```master```
```
git rebase master foo
git push origin foo
```
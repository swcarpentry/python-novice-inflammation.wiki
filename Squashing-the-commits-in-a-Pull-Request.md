If you're asked to squash (all) the commits in your Pull Request, please follow the steps below:

1. Checkout the branch you used for submitting the original Pull Request (`your-PR-branch`):
```sh
git checkout your-PR-branch
```

2. Do a soft-reset to the beginning of the branch:
```sh
git reset --soft $(git merge-base gh-pages your-PR-branch)
```

3. Create a new commit:
```sh
git commit -m "Your message"
```

4. Push the changes to your fork:
```sh
git push --force your-fork
```
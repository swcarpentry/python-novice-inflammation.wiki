If you have been asked to rebase a PR, please follow these steps:

1. **Checkout and update the `gh-pages` branch**
```sh
git checkout gh-pages
git pull https://github.com/swcarpentry/python-novice-inflammation
```

2. **Rebase the branch you used to create your Pull Request**
```sh
git rebase gh-pages <mybranch>
```

3. **Push your changes to your fork**
```sh
git push --force <your-fork>
```

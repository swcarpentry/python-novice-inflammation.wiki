Before you submit a Pull Request, you have to update your fork of our repository on GitHub.
To do that, please follow the steps below. When doing so, please replace all occurrences of `your-GitHub-username` with your actual GitHub username.

1. Navigate to the directory with our repository:
```sh
$ cd /path/to/python-novice-inflammation
```
2. Make sure you have our repository and your personal fork as remotes:
```bash
$ git remote -v
your-fork	https://github.com/your-GitHub-username/python-novice-inflammation.git (fetch)
your-fork	https://github.com/your-GitHub-username/python-novice-inflammation.git (push)
origin	https://github.com/swcarpentry/python-novice-inflammation.git (fetch)
origin	https://github.com/swcarpentry/python-novice-inflammation.git (push)
```
2. Make sure you are on the `gh-pages` branch
```sh
$ git checkout -f gh-pages
```
3. Download (pull) the latest changes from the our repository:
```sh
$ git pull origin
```
4. Upload (push) these changes to your fork:
```sh
$ git push your-fork
```

Now, you're all set for  submitting a Pull Request!
Before you submit a Pull Request, you have to update your fork of our repository on GitHub.
To do that, please follow the steps below. When doing so, please replace all occurrences of `your-GitHub-username` with your actual GitHub username.

1. Navigate to the directory with our repository:
```sh
$ cd /path/to/python-novice-inflammation
```
2. Make sure you have our repository and your personal fork as remotes:
```bash
$ git remote -v
your-GitHub-username	https://github.com/your-GitHub-username/python-novice-inflammation.git (fetch)
your-GitHub-username	https://github.com/your-GitHub-username/python-novice-inflammation.git (push)
origin	https://github.com/swcarpentry/python-novice-inflammation.git (fetch)
origin	https://github.com/swcarpentry/python-novice-inflammation.git (push)
```
If you don't see `your-GitHub-username` repository above, add it with:
```bash
$ git remote add your-GitHub-username https://github.com/your-GitHub-username/python-novice-inflammation.git
$ git fetch --all
```
2. Make sure you are on the `gh-pages` branch
```sh
$ git checkout -f gh-pages
```
3. Make sure you have the latest version of the lesson
```sh
$ git reset --hard origin/gh-pages
```
4. Download (pull) the latest changes from the our repository:
```sh
$ git pull origin
```
5. Upload (push) these changes to your fork:
```sh
$ git push your-GitHub-username
```
6. Head on over to <https://github.com/swcarpentry/python-novice-inflammation> and submit your Pull Request today!

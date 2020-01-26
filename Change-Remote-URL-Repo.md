1. List your existing remotes in order to get the name of the remote you want to change.

* **$ git remote -v**

2. Change your remote's URL to new repo url with the git remote set-url command.

* **$ git remote set-url origin https://github.com/USERNAME/REPOSITORY.git**

3. Verify that the remote URL has changed.

* **$ git remote -v**
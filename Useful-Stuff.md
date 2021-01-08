### Useful Hints found during compilation

**1. Removing obsolete links from a github repository:**

Note: For Windows Use Git Bash

git push origin --delete $(git tag -l "*v3*")

**2. Windows, changing file permissions:**

Using Git Bash...

git update-index --chmod=+x 'name-of-shell-script'

git commit -m "made a file executable"

git push

This is needed when copying files from ./ci/ from ShipDriver to another plugin that is being upgraded. Windows does not retain the file permissions when this copying is undertaken.

Dan Allen
Dan Allen @mojavelinux · 3 years ago
Owner

Make sure to set the branch to HEAD in your playbook:

site:
  title: Antora Demo Site
content:
  sources:
  - url: ./articles
    branches: HEAD

That way, it just uses the worktree. This is described here: https://docs.antora.org/antora/1.0/playbook/configure-content-sources/#use-the-git-worktree
Dan Allen
Dan Allen @mojavelinux · 3 years ago
Owner

But technically, all you need to do is run the following on the folder and Antora will use it.

git init .
touch .gitignore
git add .gitignore
git commit -m 'initialize repository'

After that, Antora works with the local files without involving git.

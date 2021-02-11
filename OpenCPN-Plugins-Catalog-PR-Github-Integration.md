Shipdriver-based plugins has experimental support for pushing metadata to a 
remote git repository. The goal is to make the process for creating pull requests
against [OpenCPN/plugins](https://github.com/opencpn/plugins) simpler.

When enabled, all metadata files are replicated to a clone of OpenCPN/plugins 
defined by the user. This clone can be used to make a PR against
OpenCPN/plugins without further actions.

To enable this support:
  - Make sure you have a clone of https://github.com/OpenCPN/plugins.git
    on Github.
  - Create a branch called *auto* in this clone.

## Master catalog builds

Create an 'auto' branch. By default this is a clone of the master branch. The auto branch of plugins will receive the plugin metadata files made by the builders. After the builds the auto branch is merged with the master to allow a pull request to OpenCPN/plugins. The metadata files for TideFinder are added to the Master catalog.

## Beta catalog builds

Delete the auto branch if it exists. Create a new auto branch based on plugins/Beta:


    $ git branch -D auto    (drop the auto branch completely)
    $ git remote update upstream   (Better safe than sorry)
    $ git checkout -b auto upstream/Beta   (Create a new auto branch based on Beta)
    $ git push -f origin auto:auto    (unconditionally overwrite the github branch)





## Providing the link to your opencpn/plugins fork

 Run the script *ci/new-credentials* in the TideFinder repo. The script will ask for the ssh url to your plugins fork repo and a secret password.
![1.plugins.jpg](https://github.com/Rasbats/managed/blob/main/images/github/1.plugins.jpg)

*  Dont forget the password...
*  The script will create an encrypted private + a public key in the *ci* directory. Commit and push these to Github TideFinder.
*  Register the new public key (displayed by new-credentials) as a deployment key with write permissions (Allow write access) on your github OpenCPN plugins fork repo (in Settings | Deploy keys)

![10.deploy.key.jpg](https://github.com/Rasbats/managed/blob/main/images/github/10.deploy.key.jpg)

![9.deploy.key.jpg](https://github.com/Rasbats/managed/blob/main/images/github/9.deploy.key.jpg)


After the builds the auto branch is merged with the Beta to allow a pull request from this branch to OpenCPN/plugins/Beta. The metadata files for TideFinder are added to the Beta catalog.

        $ cd plugins
        $ git checkout -b auto master
        $ git push origin auto:auto



  - Run the script *ci/new-credentials* in your plugin repo (the real plugin, not the OpenCPN/plugins clone).
    Script will ask for your ssh url to your clone of OpenCPN/plugins and a
    secret password [screenshot](https://github.com/Rasbats/managed/blob/main/images/github/1.plugins.jpg)
  - Don't forget the password...
  - Register the new public key (displayed by new-credentials) as a deployment
    key with write permissions (Allow write access) on your Github fork of
    OpenCPN/plugins, in Settings | Deploy Keys

    [screenshot 1](https://github.com/Rasbats/managed/blob/main/images/github/10.deploy.key.jpg)

    [screenshot 2](https://github.com/Rasbats/managed/blob/main/images/github/9.deploy.key.jpg)

  - Script will create an encrypted private + a public key in the *ci*
    directory. Commit and push these:

        $ git add ci/*.enc ci/*.pub
        $ git commit -m "Add git deployment key."
        $ git push origin master:master

   - Set environment variables in all builders e. g., Circleci, Travis and Appveyor:
      + GIT_KEY_PASSWORD:  Password entered to new-credentials.
      + GIT_REPO: The ssh-based url to your OpenCPN/plugins clone, the same as
        entered to new-credentials.

When the build is run, the git-push part will

  - Clone your clone of the OpenCPN/plugins repository
  - Add the new metadata file
  - Commit and push the change to the auto branch in your clone.

By default the changes are pushed to the 'auto' branch. The branch name can be
tweaked using the GIT\_BRANCH environment variable in the builder.

### Making a Pull Request

The builds will make commits in the auto branch, one for each build. To make
a PR from these do something like:

    $ git checkout auto
    $ git rebase master
    $ git checkout master
    $ git merge --squash auto

The rebase operation should not be strictly necessary, but will pick up
possible errors if the metadata has been changed by other means. The --squash
option lumps the too many commits in the auto branch (one for each build) to
a single one, keeping the master branch tidy.

### Security

The private ssh key created by new-credentials is encrypted using a standard DES
alghorithm. There is probably some room to crack this given the fact that part of
ciphertext is known. The encryption would be stronger if the header and trailer
of the key wasn't encrypted.

That said, given the context this should be reasonably safe. At least, a separate
ssh key is used for this purpose, a key which could be easily revoked.

### Beta catalog builds

Delete the auto branch if it exists. Create a new auto branch based on plugins/Beta:

    $ git branch -D auto                   # Drop the auto branch completely
    $ git remote update upstream           # Better safe than sorry
    $ git checkout -b auto upstream/Beta   # Create a new auto branch based on Beta
    $ git push -f origin auto:auto         # Unconditionally overwrite the github branch

After the builds the auto branch is merged with the Beta to allow a pull request from this branch to OpenCPN/plugins/Beta. The metadata files for the plugin are added to the Beta catalog.


### Bugs:

Probably plenty.
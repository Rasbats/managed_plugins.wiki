### Useful Hints found during compilation

**1. Removing obsolete links from a github repository:**

Note: For Windows Use Git Bash

As an example for removing any tags which include the name 'v3':

git push origin --delete $(git tag -l "\*v3\*")

**2. Windows, changing file permissions:**

Using Git Bash...

git update-index --chmod=+x 'name-of-shell-script' (e.g. ./ci/generic-build-raspbian-armhf.sh. wildcards are allowed e.g. ./ci/*.sh)

git commit -m "made a file executable"

git push

This is needed when copying files from ./ci/ from ShipDriver to another plugin that is being upgraded. Windows does not retain the file permissions for the copied scripts.

**3. Using wxMemoryDC:**

    `wxMemoryDC mdc(wxNullBitmap);
    mdc.SetFont( *pTCFont);

    int w, h;
    mdc.GetTextExtent(labels, &w, &h);

    int label_offset = 10;   

    wxBitmap bm(w +  label_offset*2, h + 1);
    mdc.SelectObject(bm);
    mdc.Clear();

    wxPen penText(m_text_color);
    mdc.SetPen(penText);

    mdc.SetBrush(*wxTRANSPARENT_BRUSH);
    mdc.SetTextForeground(m_text_color);
    //mdc.SetTextBackground(wxTRANSPARENT);`  ******* Removed this line to get openGL working in otcurrent_pi

**4. Copy files from shipdriver using Git**

Using git instead of a plain copy keeps the history which otherwise is lost. It also fixes the executable permissions otherwise needing special treatment on windows, see above. In the destination plugin which is to receive files from shipdriver do something like:

    $ git remote add shipdriver https://github.com/Rasbats/shipdriver_pi.git
    $ git remote update shipdriver
    $ git checkout shipdriver/master cmake
    $ git diff --staged     # check the staged changes
    $ git commit -m "Import cmake/ directory from shipdriver"

On Windows, this can be done in a plain cmd window, no bash is required. Of course, this is not limited to the cmake directory, all common stuff from shipdriver can be imported this way. After initial setup above, more directories or files can be copied just using

    $ git checkout shipdriver/master ci .circleci
    $ git commit -m "Import ci/ and .circleci directories from shipdriver"

**5. Sorting out my fork**

    $ git remote add upstream /url/to/original/repo
    $ git fetch upstream
    $ git checkout master
    $ git reset --hard upstream/master  
    $ git push origin master --force 

**6. Android Beta plugins**

To test a Beta plugin on Android:

1. On Android, edit config file manually to enable the "import" option:
     [Plugins]
     CatalogExpert=1
2. On your PC, install "adb". Many tutorials available on google.
3. On the PC, download the plugin Beta tarball of interest. For example, ends up in ~/Downloads/foo_pi.tar.gz
4. Connect the Android device to the PC by USB cable.
5. Push the plugin to the device, using adb:
      $ adb push ~/Downloads/foo_pi.tar.gz /storage/emulated/0
6. Start OCPN on the Android device.
7. Import the plugin, selecting the foo_pi.tar.gz from the /storage/emulated/0 directory.    

You may, of course, directly download the foo_pi.tar.gz tarball directly to the device, if it has been published to Cloudsmith, so skipping the "adb" steps.
Dave does not plan to enable CatalogExpert by default in Android releases. 

**7. Using pre-commit hook**

github desktop make no difference. But activate on the command line:

> cd .git/hooks
> copy pre-commit.sample pre-commit

And that's that... the pre-commit hook will check your next commit (and most likely find errors...). You can commit despite errors using git commit --no-verify, but generally it's not a good idea...

**8. sed**

`8cd /path/to/your/folder`
`sed -i 's/foo/bar/g' *`

**9. ged**

A quick way to check for unresolved Antora links after making a local build, like this (assuming the html files lives in docs/):

$ grep -r  'class="page unresolved" ' docs

It's fast and produces output like:

docs/AlternativeWorkflow/index.html:<p><a href="#Plugin-Dependencies.adoc" class="page unresolved">A Note on Plugin Dependencies</a></p>
docs/ocpn-dev-manual/5.3.1/pm-tp-language-nuance.html:<p><a href="#pi_installer_dev_setup.adoc" class="page unresolved">PI Manager Dev Setup</a>  FIXME: broken links</p>

The html filename are the same as the .adoc file besides the extension. I mostly use git grep to dig further. The links outputted are red if browsing the site with the browser.

**10. Empty Commit**

$ git commit --allow-empty -m "Trigger notification"

**11. Cherry Pick**
To cherry-pick, first list the last commits in master:

$ git checkout master
$ git log --oneline -17
63c863f (HEAD -> master, origin/master, origin/HEAD) Actually use the tag as effective version (#349)
549282c Metadata: git tag --contains -> git tag --points-at.
9de058f ci: flatpak: Drop 18.08 transition build (#346).
1e1747d ci: flatpak: aarch64: Use stable branch after 5.6.0 release.
4cc6d19 flatpak: manifest: Set runtime version to correct 'stable'
ae6ffa0 Flatpak: Copy build from sandbox before use (#348).
df30f11 flatpak: keep build dirs.
ed6f406 ci: Flatpak: Build aarch64 from stable branch after  5.6.0 release.
57d5b88 (upstream/master) update-templates: Don't forget to pdate buildwin (#133).
65546d2 Build: Fix repeated plain 'make' errors (#331).
8bddc3d update-templates: Remove unused files (#336).
7eab21c Changolog: update.
c6620bc Remove special handling of libjsoncpp in CMakeLists.
75e49cd appveyor: Use the regular win_deps.bat script for builds.
539165f PluginLibs: Remove old MSYS hacks.
fb5cfd6 PluginLibs: Restructure using sane sections.
298c16b (upstream/v3.0) CMakeLists: Only link libjsoncpp if not done by Plugin.gl (#330).

Here we can see ll commits in master added since after v3.0 was branched. The commits which patches update-templates is 8bddc3d and 57d5b88. To cherry-pick these into the v3.0 release branch:

$ git checkout v3.0
$ git cherry-pick 8bddc3d
$ git cherry-pick 57d5b88

... and push the updated v3.0 branch

**12. Remove tags**

`$ git tag -d <tag_name>`

`$ git push --delete origin tagname`
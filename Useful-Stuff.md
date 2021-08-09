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

**8. SED**

`8cd /path/to/your/folder`
`sed -i 's/foo/bar/g' *`
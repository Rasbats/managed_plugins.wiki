### Linux - finding the contents of a lib***.so

    Get the tarball download link from Cloudsmith. Then using Terminal:

    *     wget <link to tarball>
    *     tar xf tarball.tar.gz (Example: xf photolayer-3.4.2+3669.v3.4.2_ubuntu-gtk3-20.04-x86_64.tar.gz)
    *     cd tarball-name
    *     ldd $(find . -name *.so)

The output will show the names of the linked files.

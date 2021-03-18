Get the tarball download link for the plugin from Cloudsmith. Then using Terminal:

       $ mkdir tmp
       $ cd tmp     
       $ wget <link to tarball>
       $ tar xf *.tar.gz 
       $ ldd $(find . -name *.so)

The output will show the names of the linked files.

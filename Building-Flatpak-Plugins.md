Shipdriver-based plugins contains provisions to build a Flatpak version.
To build;

  - Install flatpak and flatpak-builder as described in https://flatpak.org/
  - Install the opencpn  flatpak package using latest official version on
    flathub:

          $ flatpak install --user flathub org.opencpn.OpenCPN

    Or use the provisionary beta in an rpi on top of Alec's  wardrobe (mirrors master):

          $ flatpak install --user \
              https://opencpn.duckdns.org/opencpn/opencpn.flatpakref

  - The shipdriver flatpak plugin can now be built and installed using

        $ cd build
        $ cmake ..
        $ make flatpak

Build produces a plugin tarball and metadata file.
The plugin could be tested using Import Plugin after starting opencpn
with `flatpak run org.opencpn.OpenCPN`

The actual version built depends on the source stanza in the end of the
yaml file. By default, the tip of the master branch is used.

NOTE: As of today building against the flathub version does not work
unless the .yaml file is patched, see comments in file. The long story                                                                                                                              is that the development headers are unavailable in the flathub version,
but exists in the nightly builds.


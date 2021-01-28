### Managed Plugins for OpenCPN

This guide should be read alongside the README files in the [ShipDriver repository](https://github.com/Rasbats/ShipDriver_pi).

A simplified guide is available as a ['cheat sheet'](https://github.com/Rasbats/managed_plugins/blob/main/cheatsheet/Managed.Workflow.Cheat.Sheet.pdf).

## The overall managed plugin flow

A managed plugin becomes available for an OpenCPN user in the Plugins options dialog. Here, a number of plugins are available for users so they can just click on a plugin to install it.  The managed plugins workflow is the way a plugin becomes available for users in this UI dialog.

In general, plugin code flows like this:

  - Source code is stored and eventually tagged and released on Github 
  - As soon as a change is committed a number of builder services build the code for around 10 platforms.
  - The compiled plugins are stored on cloudsmith. Here, they get a url which can be used to download them.
  - The builds also produce [metadata files](https://github.com/Rasbats/managed_plugins/wiki/Metadata-Flow) with plugin data such as name, platform, various info and the download URL.
  - The metadata files are used to create a catalog. This catalog is the underpinning for the list of plugins in the OpenCPN plugin dialog.
    
## Introduction

Alec Leamas is the main architect of the managed plugin system for OpenCPN. His guide is [[here|https://github.com/leamas/OpenCPN/wiki]].

The [[OpenCPN Developers Manual|https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:developer_manual:pi_installer_summary]] has extensive documentation for managed plugins but the workflow described in the manual differs significantly from the process described in this guide.

A managed plugin will nearly always start as a 'legacy' plugin that installs locally on the developers machine. Alec has provided new scripts to build a managed version of the plugin for OpenCPN. The legacy plugin is the starting point and the purpose of this guide is to describe the steps involved. The aim is to simplify the workflow.

The reference plugin where the development work has been carried out is [[ShipDriver|https://github.com/Rasbats/shipdriver_pi]] (Master branch). To show the process from the start [[TideFinder|https://github.com/Rasbats/TideFinder_pi]] is used as an illustration.

Mike Rossiter, who developed the ShipDriver and TideFinder plugins, assisted by testing the workflow. He has produced this guide to assist developers in making a managed plugin. Please report any errors or omissions using the issues tab of this GitHub repository.

[[Alternative Workflow for Managed Plugins|Alternative-Workflow|]]

[[A note on Plugin Dependencies|Plugin-Dependencies]]


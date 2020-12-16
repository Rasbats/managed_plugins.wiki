### Managed Plugins for OpenCPN

## Introduction

Alec Leamas is the main architect of the managed plugin system for OpenCPN. His guide is [[here|https://github.com/leamas/OpenCPN/wiki]].

The [[OpenCPN Developers Manual|https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:developer_manual:pi_installer_summary]] has extensive documentation for managed plugins but the workflow described in the manual differs significantly from the process described in this guide.

A managed plugin will nearly always start as a 'legacy' plugin that installs locally on the developers machine. Alec has provided new scripts to build a managed version of the plugin for OpenCPN. The legacy plugin is the starting point and the purpose of this guide is to describe the steps involved. The aim is to simplify the workflow.

The reference plugin where the development work has been carried out is [[ShipDriver|https://github.com/Rasbats/shipdriver_pi]] (Master branch). To show the process from the start [[another plugin|https://github.com/Rasbats/TideFinder_pi]] is used as an illustration.

[[Alternative Workflow for Managed Plugins|Alternative-Workflow|]]



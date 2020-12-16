### Alternative Workflow for Managed Plugins

### Cloud Services

The following free opensource accounts/services are required:

  - Deployment Repository [[https://cloudsmith.io/|Cloudsmith]]
  - Build Tool [[https://circleci.com/|CircleCI]]
  - Build Tool [[https://www.appveyor.com/|Appveyor]]
  - Build Tool [[https://travis-ci.org/|Travis]]
  - Source Code Repository [[https://github.com/|GitHub]]

Use the links below to see how these services are set up. Probably best to proceed in this order to avoid retracing steps.

**[[1. Cloudsmith|Cloudsmith]]**

This entity hosts the tarballs and metadata files that form the heart of the managed plugin system.

**[[2. circleci|CircleCI]]**

The purpose of the managed system is to produce installers for multiple operating systems. CircleCI hosts virtual machines for a number of OS.

**[[3. travis|Travis]]**

Hosts a virtual machine for the creation of installers for the Raspbian ARMHF system.

**[[4. appveyor|Appveyor]]**

A virtual machine for making Windows OS installers.

**[[5. github|GitHub]]**

For this guide the plugin [[TideFinder_pi|https://github.com/Rasbats/TideFinder_pi]] will be used. Some changes to the settings for the repository on GitHub are needed.

**[[Plugin Adaptation|Plugin-Adaptation]]**

Go to this section for a description of the additional files needed to enable the plugin to be compiled and hosted by the cloud services. Also the changes to CMakeLists.txt for the plugin and the changes to the source code.

**[[Cloud Service Changes|Cloud Service Changes]]**

Go to this section for a description of the additional files needed to enable the plugin to be compiled and hosted by the cloud services. Also the changes to CMakeLists.txt for the plugin and the changes to the source code.



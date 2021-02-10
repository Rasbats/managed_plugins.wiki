### The metadata flow

The managed plugin workflow produces, besides the plugin tarballs, also metadata files with info such as name, platform, descriptions and download url. Each build produces a separate metadata file.

The goal for a plugin is to get this metadata into the opencpn catalog. When present here, the plugin is available in the user GUI.

The catalog is maintained in the [plugins project](https://github.com/opencpn/plugins). The way to make the plugin be part of the catalog is:


* Clone the plugins project
* The cloned plugins project has a subdirectory metadata/. 
* Copy new plugin metadata from the builds to the metadata/ directory
* Add and commit the new metadata files.
* Make a pull request against the plugins project.

The flow is supported by the git-based workflow described in 
[git catalog push page](https://github.com/Rasbats/managed_plugins/wiki/Catalog-PR-git-integration)

[[Return to the home page|Alternative Workflow]]
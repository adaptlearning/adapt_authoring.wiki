## Upgrading to a Newer Version

When you launch the authoring tool by running `node server`, the authoring tool automatically checks if a new version is available. If it is, a message will be displayed in the server console log informing you so. If a newer version is not available, the versions of the authoring tool and the framework that you are running will be reported in the server console. 

To upgrade, open a console/terminal and navigate to the authoring tool root folder&mdash; the same directory where you run `node server`. 

run `node upgrade.js`, then a prompt will ask you if you'd like to continue. If you would, simply press the enter/return key to accept the default of "(Y)".

This will upgrade the app to the latest version. When the upgrade is completed, run `node server` to launch the server; or if it is already running, refresh the page in the browser.

### Legacy upgrades

If you're upgrading an installation of the authoring tool v0.1.1 or below, see [this page](Upgrading-from-legacy-versions) for more information.

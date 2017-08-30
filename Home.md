Welcome to the dotpackage-assistant wiki!

DPA is a script created for a customer at short notice, due to urgency: If you install an Asset Store package in Unity 2017 and below it doesn't work well with version control and it doesn't have any memory of other installed packages.
Since the old package format and VCS integration are being reviewed or superseded and the customer's need was quite urgent, it was decided that we should write a script, reasonably quickly, to help the customer work around these issues.

This is **not** Unity's new package manager.

## The problem in more detail
Say you have a package A1, you install it into a Perforce controlled project and the files you elect to install (and any that are created along the way) are added to your project and opened for add to version control automatically. Check these in and forget about them. Sometime later package A2 comes out to update A1. You install this and two things are apparent:
No record was kept with the project about what you installed from A1, so if you blat A2 over the top you could easily end up with orphaned files.
The upgrade process didn't interface with Perforce and open any files for edit, it just steamrolled them and Perforce is none the wiser until you tell it to resolve your workspace. This isn't foolproof - you could miss needed files or accidentally add stuff you don't need.

## Proposed solution
Roughly:
Before making any changes, examine the package contents and see if any of the files potentially overwrite other files in the project. Inform the user about potential overwrites. Recommend that the user uninstall old packages when newer versions come along to avoid orphaning files.
Before installing a package, open the potential destination files for edit if they are already known to version control (unchanged files can be reverted later).
When installing a package, add a manifest of the files that were installed such that we can later remove them if we need to and also to guard against package installations that overwrite other packaged files. This manifest should be added to version control.
When reinstalling a package, any new files that are installed should be merged into the existing manifest for the package. We shouldn't lose any information about previous installations, if possible to avoid it.
In the case of users who already have installed packages, the script should provide the ability to extract information from the package file and create a manifest from it. This will be less accurate than a manifest based on a package installation managed by the script, as it will include the entire package contents and miss any generated files, but will be better than guessing...

## How to use the script
Add it to your project in Assets/Editor. It adds a menu entry "Window->DotPackage Assistant" which brings up a window like so:
[[images/MainMenu.png]]

Lets go through the elements in detail:
### Package Manifest Directory
The script creates .manifest files in this directory for any packages it installs, or extracts manifests for. The directory will be created on demand. It is relative to the project root. Manifests created by the script will be automatically marked for add or opened for edit in version control.
### Uninstall Package
Pressing this button will bring up a browser for you to select a .manifest file associated with a package you wish to uninstall. Obviously said package needs to have a manifest generated during installation or extracted from a .unitypackage file (see Debug Operations for the latter). If you select a manifest from a package installed with this script, only the files that were installed will be removed. If you're using an extracted manifest, all of the package files will be removed. It is for this reason that installing packages with this tool is recommended if you want to use it to uninstall them.
Empty directories that contain package files will be deleted.
If version control is enabled, the files that are removed will be opened for delete.
The manifest file is removed at the end of the uninstallation process and after that, there is no longer any record of the package installation.
### Install Package
This has a few steps to it.
It brings up a file browser for you to find a .unitypackage file to install. The package contents are enumerated and three checks are performed:
If you are reinstalling a package you've previously installed with this script (i.e. there is already a matching manifest for this package), it will inform you that the manifest will be updated. This is fine - unitypackages are designed to be partially installed.
If it looks like the contents of the package could overwrite files that are listed as the contents of other installed packages, it will recommend that you uninstall these packages first. This includes previous versions of the package, if you are upgrading to a new version of an existing package. You can go ahead and install over the top anyway, but this could have two side effects:
You may leave orphaned files in your project (files that were installed as part of a package but that are now loose, as you've partially overwritten the package contents with a new package)
You may later try and uninstall the old package, which will probably delete files that are part of the later package - this is a bad idea. You'll probably save confusion later on and avoid problems if you uninstall old packages before you upgrade. (TODO: the script could be extended to remove overwritten files from other manifests - would be relatively easy)
If it looks like the package installation could overwrite loose files, which are files that exist in your project but don't look like they come from packages installed with this script, you will be warned about this and the files will be listed in the console. You should examine this list carefully before you proceed to install the package.
The installation process is a bit less smooth than I'd like because packages can contain scripts and these can cause what we call a domain reload when the package contents are imported. This means we lose all the loaded data in this script. This isn't the end of the world, as the necessary data is serialised out to temporary files and can be recovered after the domain reload is complete. It does however mean that in many cases, you will need to press an additional button to complete the package installation after all the imports are done. A dialog will pop up telling you this.
[[images/AboutToInstall.png]]

Once you hit 'Understood' the Unity Package Installer will appear as though you were just installing a regular package. You can select what files you want, as usual.
[[images/ImportPackage.png]]

When you hit the import button the package contents will be imported.
If no scripts were imported and we avoided the domain reload, you should see the following dialog appear (don't worry if it doesn't!):
[[images/InstallationSuccessful.png]]

Just hit 'Install' and the manifest will be added to the Package Manifest Directory and to version control where used.
If the script couldn't automatically finish off the package installation process due to importing scripts and having to reload the domain, an additional button will appear in the package assistant like so:
[[images/FinishInstall.png]]

'Finish Package Installation' in the image above will write the package manifest to the Package Manifest Directory and add the manifest to version control where used.
That should be it - installation done!

The following are debug and/or advanced operations.
### Extract Manifest For Installed Package
This will bring up a file dialog for you to select a .unitypackage to gather data from and create a .manifest file for in the Package Manifest Folder. You will only want to do this if you need to add manifests for packages you have previously installed without using this assistant. Please bear in mind the following caveats:
all files in the package will be considered installed - it cannot know what files were actually installed by you in the past (see note below). Be very careful when you uninstall packages that you have extracted manifests for using this button!
It has no knowledge of files that were generated by the package import process that are not actually files in the package itself. Manifests for packages that were installed with this assistant do have that information, because that process takes a snapshot of the project before package installation and compares it to the state after installation and import. We can't do that for extracted manifests.
### Purge Temp Files
This will delete the temporary files that contain the data used to Finish Package Installation. You shouldn't need to use this button routinely - only if the assistant crashes during installation and leaves some weird data around.
No labels Edit Labels

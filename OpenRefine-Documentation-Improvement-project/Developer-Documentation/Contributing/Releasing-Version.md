When releasing a new version of Refine, the following steps should be followed:

1. Make sure the `master` branch is stable and nothing has broken since the previous version. We need developers to stabilize the trunk and some volunteers to try out `master` for a few days.
2. Change the version number in [RefineServlet.java](http://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/RefineServlet.java#L62).
3. Compose the list of changes in the code and on the wiki. If the issues have been updated with the appropriate milestone, the Github issue tracker should be able to provide a good starting point for this.
4. Tag the release candidate in git and push the tag to Github. For example:
```
git tag -a -m "Second beta" 2.6-beta.2
    git push origin --tags
```
5. Set up build machine. This needs to be Mac OS X, but can be run in a VM. The machine also needs a code signing certificate with the name "OpenRefine Code Signing" installed, but this can be a self-signed certificate. It can be created using the OS X Keychain Access utility.
6. [Build the release candidate kits using the shell script (not just Ant)](https://github.com/OpenRefine/OpenRefine/wiki/Building-OpenRefine-From-Source). This must be done on Mac OS X to be able to build all 3 kits, although Linux can be used for Linux & Windows builds:
```
./refine dist 2.6-beta.2
```
7. Upload the kits to Github releases [https://github.com/OpenRefine/OpenRefine/releases/](https://github.com/OpenRefine/OpenRefine/releases/) If running OS X in a VM, it's probably quicker and more reliable to transfer the kits to the host machine first and then to Github. Finder -> Go -> Connect -> smb://10.0.2.2/
8. Announce the beta/release candidate for testing
9. Repeat build/release candidate/testing cycle, if necessary.
10. Tag the release in git. Build the distributions and upload them. 
11. [Update the OpenRefine Homebrew cask](https://github.com/OpenRefine/OpenRefine/wiki/Maintaining-OpenRefine's-Homebrew-Cask) or coordinate an update via the [developer list](https://groups.google.com/forum/#!forum/openrefine-dev)
12. Verify that the correct versions are shown in the widget at [http://openrefine.org/download](http://openrefine.org/download)
13. Announce on the [OpenRefine mailing list](https://groups.google.com/forum/#!forum/openrefine).
Welcome to the NetBeans installers wiki!

**Summary** Publication is the act that occurs after a GitHub release has been activated. We consider publication to
be the act of updating the link to the (newly) released version of Apache NetBeans.

# This page describes the steps involved in publishing Apache NetBeans installers

The following steps are to be taken.

1. Apache NetBeans publishes a new release as a zip file at the Apache NetBeans public URL.
   * for release candidates, this is https://nightlies.apache.org/netbeans/candidate/netbeans/
   * for releases this is https://dlcdn.apache.org/netbeans/netbeans
   This step happens outside of this organization: Friends of Apache NetBeans (FoAN).
2. After being triggered by the Apache release committee, we start the packaging of the installers by updating the links and SHA sum values in the file `build.properties` in the root of this repository .<br/>
   a. FoAN updates the link to the zip file and the SHA sum value, and if required, the links to the platform-specific JDKs and their SHA values, in the file `build.properties`.<br/>
   b. FoAN runs the GitHub **validate** action to validate and optionally download the zip and verify those against the sha values.
2. FoAN creates a tag and a release based on that tag. Both can be created on the page [Releases](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases).
4. FoAN runs the **build** action on the [Build Action](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/actions/workflows/build.yaml), based on the tag and for this release. This should result in 6 installers: 3 variants for Linux: `.deb` in x64 and arm flavor, and `.rpm` in x64 flavor; 2 for macOS in x64 and arm flavor, and 1 for Windows in x64 flavor.<br/>
  The current (as of 2026-02-17) build script creates the installers and pushes all but the macOS-specific installers to the release.
4. The macOS installers need some extra processing, which is started in the build job. This notarization process takes some time. We will not wait for it to complete. Instead we simply let some time (typically 1 hour) pass. 
5. After that hour, we trigger the final Staple step for the macOS installers. This runs the X-code stapler. After the stapling completes, the installer with the stapled ticket to it is uploaded to the release.
6. We can now publish the release on the releases page, possibbly after updating the release notes.
7. To make the release visible on the [installers page](httsp://installers.friendsofapachenetbeans.org), we need to switch to the [installers-site Actions](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers-site/actions) and run the update and thereafter the Deploy action.
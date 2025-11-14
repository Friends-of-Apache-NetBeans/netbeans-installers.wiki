Welcome to the NetBeans installers wiki!

**Summary** Publication is the act that occurs after a GitHub release has been activated. We consider publication to
be the act of updating the link to the (newly) released version of Apache NetBeans.

# This page describes the steps involved in publishing Apache NetBeans installers

The following steps are to be taken.

1. Apache NetBeans publishes a new release as a zip file at the Apache NetBeans public URL.
   * for release candidates, this is https://nightlies.apache.org/netbeans/candidate/netbeans/
   * for releases this is https://dlcdn.apache.org/netbeans/netbeans
   This step happens outside this organization: Friends of Apache NetBeans (FoAN).
2. After being triggered by the Apache release committee, we start the packaging of the installers by updating the links and SHA sum values.<br/>
   a. FoAN updates the link to the zip file and the SHA sum value, and if required, the links to the platform-specific JDKs and its SHA value, in the file /build.properties.<br/>
   b. FoAN runs the GitHub **validate** action to validate and optionally download the zip and verify those against the sha values.
3. FoAN runs the **build** action. This should result in 6 installers; 3 variants for Linux: deb in x64 and arm flavor, and rpm in x64 flavor; 2 for macOS in x64 and arm flavor, and 1 for Windows in x64 flavor.<br/>
  The current (as of 2025-11-02) build script creates the installers but doesn't release them yet.
4. We propose to include the GitHub release action in the build step and do the publishing in a follow-up step. This results in released artifacts as far as the 
5. Built and signed installers. 
  * The Linux installers are good to go without additional signing.
  * The signing of the macOS installers is done by nbpackage.
  * The signing for the Windows installers is done using the SignPath `signpath/github-action-submit-signing-request@v1` actions plugin.
   The values used for `secrets.SIGNPATH_API_TOKEN` and `secrets.SIGNPATH_ORGANIZATION_ID` are to be configured on the signpath.io 
   web portal with the appropriate credentials.
6. Download the installers and validate (test) them, including testing the SHA256sums.
7. Create a git tag with `git tag -a <tagname>` and push the tag to origin. e.g. `git tag -a v29-rc1; git push origin --tags`.
8. Create a release on the [releases page](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases) using the created tag. Start by creating a Draft with the **Draft a new release** button. Select the tag you created in tag 7 and fill in the details as required.
9. Upload the tested installers to the release using the **Attach binaries by dropping them here or selecting them **.
10. Publish the release after uploading with the button at the bottom of the page. This makes the release and its artifacts public.
11. **Publishing** The manual follow-up step is to update the links to the installers in the sibling of this repo, https://github.com/Friends-of-Apache-NetBeans/netbeans-installers-site.
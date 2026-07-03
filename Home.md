# Building and publishing Apache NetBeans installer packages.

## TL;DR.
* Choose a NetBeans and JDK combination. Example `nb29` and `zulu-25`.
* Combine the names in a release tag e.g `nb29-zulu-25`. Create the release with that tag on the releases page.
* In the build action, enter the release, the  netbeans and jdk names given before (nb29-zulu-25, nb29, and zulu-25).
* Select if you want signing for Apple macOS and/or Microsoft Windows.
* Select which packages you want from deb_x86, deb_arm64, rpm_x64, windows_x64, macos_x64, and/or macos_arm64.
* Press the run action button. The build step for all takes between 3 and 10 minutes, with the windows variant taking the longest.
* If you want your macos packages stapled, wait approximately one hour and the run the *staple* action.
* All packages should become visible in the release page.
* To publish press the publish button on the release page.
* To make the packages visible on the website, move over to the site repo and run the *update* and *deploy* actions in that order.

## Detailed steps to publish a release of Apache NetBeans installers

1. Apache NetBeans publishes a new release as a zip file at the Apache NetBeans public URL.
   * for release candidates, this is https://nightlies.apache.org/netbeans/candidate/netbeans/
   * for releases this is https://dlcdn.apache.org/netbeans/netbeans
   This step happens outside of this organization: Friends of Apache NetBeans (FoAN).
2. After being triggered by the Apache release committee, we start the packaging of the installers 
   by updating the links and SHA sum values in the file `nbXY.properties` in the root of this repository, where XY is the netbeans release version. Example `nb29.properties`<br/>
   a. Update the link to the zip file and the SHA sum value.
   b. If the JDK version needs updating, create or the links to the platform-specific JDKs and their SHA values, in the file
   JDKNAME.properties. Example: `zulu-25.properties`<br/>
   c. Run the GitHub **validate** action to validate and optionally download the zip and verify those against the sha values.
2. Create a tag and a github-release based on that tag. Both can be created on the page [Releases](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases). Example tag and release tag `nb29-zulu-25`.
4. Run the **build** action on the [Build Action](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/actions/workflows/build.yaml), based on the tag for this release.
In the build action form you need to supply the release-tag, and supply the netbeans version and jdk version you want into the release.  For the example values that would be nb29 and zulu-25.
 Select if you want the windows and macos packages signed. Then select which packages you want built.
 This should result in max 6 installers: 3 variants for Linux: `.deb` in x64 and arm flavor, and `.rpm` in x64 flavor; 2 for macOS in x64 and arm flavor, and 1 for Windows in x64 flavor.<br/>
  The current (as of 2026-02-17) build script creates the installers and pushes all but the macOS-specific installers to the release.
4. The Apple macOS installers, when to be signed, need some extra processing, which is started in the build job. This notarization process takes some time. We will not wait for it to complete. Instead we simply let some time (typically 1 hour) pass.
5. __Optional__, if signing is wanted. After that hour, we trigger the final *Staple* step for the macOS installers. This runs the X-code stapler. After the stapling completes, the installer with the stapled ticket to it is uploaded to the release.
6. To make the release visible to te public, you must publish it, 
6. We can now publish the release on the releases page, possibbly after updating the release notes and by using the *publish* button.
7. To make the release visible on the [installers page](httsp://installers.friendsofapachenetbeans.org), we need to switch to the [installers-site Actions](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers-site/actions) and run the *Update* and thereafter the *Deploy* action. Again provide the release tag in the *update* action form.

When you are testing, please build one (or more) Linux variants only, they are the quickest, and do not incur extra load to the signing process.

## Additional JDK variants.

Currently we have `zulu-25`, `zulu-21`, `temurin-25`, `zulufx-25`, and `none` (for no bundled JDK) to choose from. If you want another, say zulu-26, create a new `.properties` file e.g. `zulu-26.properties`. Use one of the other properties-files as template and adapt the values. Make sure to update the url and sha values.

You can then use that jdk as choice file in your next build.

Also, whenever a new update of one of the JDK LTS releases is published, someone should update the associated file(s), so the next builds use the newest releases of those JDKs.

__Note:__ When you add a JDK properties file, like `zulu-26`, please also update the choices in the [Build.yaml](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/.github/workflows/build.yaml) file, so it can be selected by the publisher.

## The role of the *.properties file.

The build properties file specifiess the nbpackage version with url and sha value.
It also specifies the default netbeans and jdk choices, as well as the package-publisher.
Through the way the property files are combined, the values in the nbXY and the jdk properties file can override the
values as given in the build.properties file, thereby making it almost effortless to build different nb and jdk combinations.

You can find examplees of the properties files for the latest FoAN build below.

*build.properties file*
```properties
netbeans.properties=nb29.properties
jdk.properties=zulu-25.properties
package.publisher="<a href='https://www.friendsofapachenetbeans.org'>Friends of Apache NetBeans (FoAN)</a>"

# following lines only have to change for an nbpackage update
nbpackage.url=https://dlcdn.apache.org/netbeans/netbeans-nbpackage/1.0/nbpackage-1.0-bin.zip
nbpackage.sha=585bd2dadb28c4d3e4bfe97f41e058975bd9a95d960bb620fa5b3b907e3c6d40fc63024a5a592739d9e8a510c90dd8a5ec24a170f5153f0a21bf6086596ed5a4
```

The above content of the `build.properties` file will make the default build to be *NetBeans 29* bundled with the *zulu-25* FDK.
The 

*nb29.properties file*
```properties
netbeans.version=29

netbeans.url=https://downloads.apache.org/netbeans/netbeans/29/netbeans-29-bin.zip
netbeans.sha=62d953d4b7a9ecdfe4db8b51120ad371f9046936af4b24d2ac880b680a5b11cd9475cf899f13d3027986451497cd7f9b5d89620c438d02da7809c38b5332ae83
```
*zulu-25.properties file*
```properties
jdk.version=25.0.2
jdk.variant=zulu-25
jdk.vendor=Azul Zulu
jdk.releasenotes.link=https://docs.azul.com/core/release-notes
jdk.trademark.line="'Azul' and 'Azul Zulu' are trademarks or registered trademarks of Azul Systems, Inc."
jdk.maindownloadpage=https://www.azul.com/downloads/
# jdk.features='Keep commented for no extra Features'
jdk.linux.x64.url=https://cdn.azul.com/zulu/bin/zulu25.32.17-ca-jdk25.0.2-linux_x64.zip
jdk.linux.x64.sha=664f14258596537add2e4e91446594a451cd2710dba88f24533ba0e084bdc972

jdk.linux.arm.url=https://cdn.azul.com/zulu/bin/zulu25.32.17-ca-jdk25.0.2-linux_aarch64.tar.gz
jdk.linux.arm.sha=f7295abb1decb2f6e0ea9f760a70917f2d47356db4366d615c7ab9b01c3c6866

jdk.windows.x64.url=https://cdn.azul.com/zulu/bin/zulu25.32.17-ca-jdk25.0.2-win_x64.zip
jdk.windows.x64.sha=90bcbbcbe2fb7aec43ce8fd2efa024fcc48f00bbdcd7a76b58f912d6b97e6d56

jdk.macos.arm.url=https://cdn.azul.com/zulu/bin/zulu25.32.17-ca-jdk25.0.2-macosx_aarch64.tar.gz
jdk.macos.arm.sha=537ac74fa1ca2c4dd8f6063ddede0138ae4a896f128bfe10b428a7dcc4aa929f

jdk.macos.x64.url=https://cdn.azul.com/zulu/bin/zulu25.32.17-ca-jdk25.0.2-macosx_x64.tar.gz
jdk.macos.x64.sha=fe22346c192920c5b84b23f4aa24e3debb0bb94fc428016f7c2b2c7790c82780

```
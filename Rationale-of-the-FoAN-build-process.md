*Summary*

Friends of Apache NetBeans provides this build service of *Apache NetBeans installers* by means of GitHub actions that build and sign
installers or installable packages.
The build actions can be triggered by any author with write access to this repository, particularly by Apache NetBeans Program Committee members.
All publications of builds should follow the Apache NetBeans Program Committee publication rules.
The configuration of a new build and signing process is described in [Dummy's-Guide:-Publishing-Apache-NetBeans-Installer-Package](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/wiki/Dummy's-Guide:-Publishing-Apache-NetBeans-Installer-Packages)

# History

to be filled in.

# Apache NetBeans needs OS specific installers.

The Apache NetBeans Program Committee found that many end users prefer a familiar way to install software on their hardware.

For Microsoft Windows users, that means an EXE file of an MSI package or similar.
For Apple macOS users, PKG files or DMG images.
For Linux DEB or RPM files.

Each of the mentioned operating systems is available on at least two relevant hardware platforms.

# What is an installer?

As always, that depends. Also note that for all platforms, except Windows, *installer* is a misnomer, since the name implies that it is something that does something, in particular installing software, which implies that an installer is a kind of program. For the Windows variant, that is true, for all the other OS-es it is not. For those, the better name is *package*, a container with prescribed structure and semantics. The actual installation is then done by a OS specific and native installer programme, which verifies the integrity of the package and then unpacks and configures or registers the software under installation.

In particular, on Windows and Apple macOS, an installer or package to be accepted by the target platform must be signed. Of course, the way of *signing* is OS specific. Also note that signing requires an authenticated certificate or similar, which may cost money. 

# Avoid single points of failure.

The Apache NetBeans project is maintained by a group of volunteers and is remarkably stable. The common goal is to keep the platform and its derived work alive and kicking. That implies the group wants to avoid binding specific tasks to specific people for various obvious reasons.

# Role Friends of Apache NetBeans (FoAN).

The rules of the Apache Software Foundation (ASF) appear to prohibit distributing binary programs under the ASF banner, so all installers up to now have been created and published outside the ASF.

In 2024, it was decided to start a subproject to establish a stable project outside ASF, with the intention of making the creation of installers and packages independent of any single well-known member of the Apache NetBeans developer group. The said member maintained a working setup as a repository. A local clone of the repository on a specific OS allows the creation (and signing) of installers or packages.
However, it was also possible to run the creation of the installer or package as a build service on GitHub. At that time, signing was left as a second step after the building and required downloading the installer/package, signing it and uploading the result back to the published directory. To do this, you need a Windows machine to sign the Windows installer and an Apple ARM machine to sign the macOS packages. Not everyone who would be willing to pick up an installer build and publish task may have all that hardware available, and typically does not use such a mix on a daily basis.

# Apache NetBeans Program Committee rules

The Apache NetBeans bylaws state that any publication of software and documentation must comply with the following minimum rules:
* All software must be tested before being published.
* Before publishing a point release (in contrast to an RC release), it needs to undergo a voting process, in which program committee members (PCM) have a binding vote.
* The products that are published by Apache NetBeans PC are a source archive and a zip file that can be considered as the binary, since said zip includes everything to run Apache NetBeans, with the exception of a JDK.
* Derived work (in particular, installers or packages) may only be published after the official Apache NetBeans (previous point) release has been published
* All and any acts of publishing must be done by a Program Committee Member.

Whether an installer or package needs to include a JDK or not is still under debate. Both ASF and the Apache NetBeans PC rules are either confusing, restrictive, or a combination of both, and, as of now (2026-07-05), are still under debate.

Throughout history, various installer/package variants existed, with or without JDK.

* ASF rules prohibit including a JDK, which is the main reason why the installer/package effort is outside of ASF. 
* Ease of use appears to prefer the inclusion of a JDK.
* Java tradition is to install the JRE or JDK as a separate artefact. With an IDE like Apache NetBeans, we expect the end user (a developer) to be able to deal with a Java installation. For an Apache NetBeans Platform-based application, other rules may apply.
* There are voices that infer that publishing a derived artefact, such as an installer/package, must include a JDK.

Regarding the last point, we (FoAN) say that the installer/package is *not* the same as a zip file, but is derived from it. It is both *transformed* and *enhanced* to comply with the platform-specific format and integrity requirements. This makes it *not* the same as the zip file. Including a JDK both complicates the work and increases the number of installers/packages that need to be created. For instance, for Apple macOS, without the JDK, you only need one installer, since the JDK makes it hardware (arch) specific. The Apache NetBeans IDE is, like many Java programs, completely ARCH agnostic. With a JDK, you need two. Same for the other OS-es.

## Make developer independence great.

The transfer included creating a clone or a fork of the existing installers repository.

The main requirement that FoAN focused on is to make the build-and-sign process independent of specific individuals, without throwing ASF of Apache NetBeans PC rules overboard.

When the task of completing the installer's project was transferred to FoAN, it was quickly decided that the signing step should be made an integral part of the build process and run under the provided build service.

* Certificate contract for Apple and Windows to be signed and paid by FoAN.
FoAN is a legal entity according to Dutch law,  with an active board.

* To build, sign, and publish, one technically needs rights to [this](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/) and the [netbeans-installers-site](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers-site/) repository. This is automatically enforced by GitHub. 

* To comply with the PC rules, the individual who builds and publishes must be a PCM. This implies that we, FoAN, will invite willing PC members as authors in said repositories. As far as future development goes, the same rules, way of working, and etiquette that apply to the Apache repositories apply.

* The work to be done by a PCM that wants to publish the next installer is laid out in [Dummy's-Guide:-Publishing-Apache-NetBeans-Installer-Package](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/wiki/Dummy's-Guide:-Publishing-Apache-NetBeans-Installer-Packages)

## FoAN naming rules.

We strongly think that when an installer/package includes more than just the Apache NetBeans binary code, that fact should be reflected in the name of the artefact. For instance, for Windows x86 and Apache NetBeans 30, when the exe file contains a JDK, zulu-25 in the example, then the name should be something similar to *`Apache-NetBeans-30-zulu-25.exe`*. Without a JDK it can be *`Apache-NetBeans-30.exe`*. Similar for the other platforms. For Windows, we currently only provide an x86 hardware platform release, which is why for Windows the ARCH part is missing. When no JDK is included, the ARCH tag can be omitted, or be changed to `noarch` or `all`. See the [releases](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases) page for examples.

--- still under hand





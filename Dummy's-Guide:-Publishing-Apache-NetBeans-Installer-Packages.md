The below is an AI-generated and human-edited simplified version of https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/wiki#building-and-publishing-apache-netbeans-installer-packages.

### Before You Start
- Decide on your NetBeans version (e.g. `nb29`) and JDK (e.g. `zulu-25`)
- Confirm the Apache release zip is available at the public URL:
  - **Release candidates:** https://nightlies.apache.org/netbeans/candidate/netbeans/
  - **Final releases:** https://dlcdn.apache.org/netbeans/netbeans

---

### Step 1 — Update Properties Files

All properties files live in the root of the [netbeans-installers repository](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers).

1. Open [nb29.properties](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/nb29.properties) (replace `29` with your NetBeans version) and update:
   - `netbeans.url` — link to the new zip file
   - `netbeans.sha` — the corresponding SHA checksum
2. If the JDK needs updating, open (or create) [zulu-25.properties](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/zulu-25.properties) (replace with your JDK name) in the same root directory and update the URL and SHA for each platform: `linux.x64`, `linux.arm`, `windows.x64`, `macos.x64`, `macos.arm`
3. Run the **Validate** GitHub Action to confirm all URLs resolve and checksums match

---

### Step 2 — Create a Release Tag

1. Go to the [Releases page](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases).
2. Create a new tag combining the NetBeans and JDK names, e.g. `nb29-zulu-25`.
3. Create a GitHub Release using that same tag.

---

### Step 3 — Run the [Build Action](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/actions/workflows/build.yaml)

1. Go to the [Build Action](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/actions/workflows/build.yaml) and click **Run workflow**.
2. Fill in the form. For example:
   - **Release tag:** `nb29-zulu-25` (i.e., this is the [nb29-zulu-25](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases/tag/nb29-zulu-25) tag)
   - **NetBeans version:** `nb29` (i.e., this is the [nb29.properties](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/nb29.properties) file)
   - **JDK version:** `zulu-25` (i.e., this is the [zulu-25.properties](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/zulu-25.properties) file)
   - **Signing:** toggle on/off for macOS and/or Windows
   - **Packages:** select any combination of `deb_x86`, `deb_arm64`, `rpm_x64`, `windows_x64`, `macos_x64`, `macos_arm64`
3. Click **Run** — expect 3–10 minutes (Windows takes longest)

This produces up to 6 installers: 2 Linux `.deb` (x64 + arm64), 1 Linux `.rpm` (x64), 2 macOS (x64 + arm64), 1 Windows (x64). All non-macOS installers are pushed to the release immediately.

> 💡 **Testing?** Build Linux variants only — they're fastest and don't touch the signing pipeline.

---

### Step 4 — Staple macOS Packages *(only if macOS signing was enabled)*

1. Wait ~1 hour for Apple notarization to complete in the background.
2. Run the **Staple** Action — this runs the Xcode stapler, attaches the notarization ticket to each macOS installer, and uploads them to the release.

---

### Step 5 — Publish the Release

1. Go to the [Releases page](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/releases).
2. Review and update the release notes, if needed.
3. Click **Publish**.

*Note*: Pressing the publish is the act of publication. It can´t be reverted and therefor should only be done when all checks test positively, in particular the required tests of the installers/packages and the fact that the official Apache NetBeans zip file for this release has been made publicly available by some PCM.

There are various organisations or downstream installations services, such as Winget, that uses the releases from this repository and do not look at the installers website mentioned below.

---

### Step 6 — Update the Installers Website

1. Switch to the [installers-site Actions](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers-site/actions).
2. Run the **Update** Action, providing the release tag (e.g. `nb29-zulu-25`).
3. Run the **Deploy** Action.

The new installers will now be visible at https://installers.friendsofapachenetbeans.org ✅

---

### Adding a New JDK Variant *(optional)*

1. Create a new file in the root of the [netbeans-installers repository](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers), e.g. `zulu-26.properties`, copying [zulu-25.properties](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/zulu-25.properties) as a template.
2. Update all URLs and SHA values for each platform.
3. Add the new JDK as a selectable option in [Build.yaml](https://github.com/Friends-of-Apache-NetBeans/netbeans-installers/blob/main/.github/workflows/build.yaml).

Currently available JDK options: `zulu-25`, `zulu-21`, `temurin-25`, `zulufx-25`, and `none` (no bundled JDK).

**Note:** Even though you provide a new JDK variant, the **Setup JDK** step in the process will use Zulu. I.e., the Java process of the build uses Zulu, even though the JDK variant of your choice will be downloaded and included in the build, as you'll see in the **Valide and cache** step.


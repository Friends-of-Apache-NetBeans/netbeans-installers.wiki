## Publishing Apache NetBeans Installer Packages

### Before You Start
- Decide on your NetBeans version (e.g. `nb29`) and JDK (e.g. `zulu-25`)
- Confirm the Apache release zip is available at the public URL

---

### Step 1 — Update Properties Files

1. Open `nbXY.properties` (e.g. `nb29.properties`) and update the zip URL and SHA checksum
2. If using a new or updated JDK, open (or create) the corresponding `JDKNAME.properties` (e.g. `zulu-25.properties`) and update all platform URLs and SHA values
3. Run the **Validate** GitHub Action to confirm URLs and checksums are correct

---

### Step 2 — Create a Release Tag

1. Go to the **Releases** page on GitHub
2. Create a new tag combining the NetBeans and JDK names, e.g. `nb29-zulu-25`
3. Create a GitHub Release using that tag

---

### Step 3 — Run the Build Action

1. Go to the **Build Action** page
2. Fill in the form:
   - **Release tag:** `nb29-zulu-25`
   - **NetBeans version:** `nb29`
   - **JDK version:** `zulu-25`
   - **Signing:** toggle on/off for macOS and/or Windows
   - **Packages:** select from `deb_x86`, `deb_arm64`, `rpm_x64`, `windows_x64`, `macos_x64`, `macos_arm64`
3. Click **Run** — expect 3–10 minutes (Windows takes longest)

> 💡 **Testing?** Build Linux variants only — they're fastest and don't touch the signing pipeline.

---

### Step 4 — Staple macOS Packages *(only if macOS signing was enabled)*

1. Wait ~1 hour for Apple notarization to complete
2. Run the **Staple** Action — this attaches the notarization ticket to the macOS installers and uploads them to the release

---

### Step 5 — Publish the Release

1. Go to the **Releases** page
2. Review and update the release notes if needed
3. Click **Publish**

---

### Step 6 — Update the Installers Website

1. Switch to the **installers-site** repository
2. Run the **Update** Action, providing the release tag (e.g. `nb29-zulu-25`)
3. Run the **Deploy** Action

The new installers will now be visible on the public website. ✅

---

### Adding a New JDK Variant *(optional)*

1. Create a new file, e.g. `zulu-26.properties`, copying an existing one as a template
2. Update all URLs and SHA values for each platform
3. Add the new JDK as a selectable option in `Build.yaml`
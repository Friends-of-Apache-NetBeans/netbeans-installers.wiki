# [SignPath](https://signpath.io) for Windows signing.

## Creating or installing certificates

<img width="799" height="64" alt="image" src="https://github.com/user-attachments/assets/08eaaae5-6c84-49ec-9100-fbe9b0a5b9a0" />

Click on the certificates button.

You can create a test certificates here or import a certificate.

At the moment (2025-11-14), we use a test certificate: `FoAN test`.

## Define a project

At the moment, we have one project: `FoAN installer`. This is configured in build_yaml file as `project-slug`.

The project is configured with signing policies. You can have multiple. At the moment, we use **test signing**, with the slug `test_signing`
As soon as we have a certificate, we will use the signing policy named *GlobalSign* with slug `global_sign`. This needs to be configured in the build.yaml file as `signing-policy-slug`.

## Artifact configuration

We use only one configuration which says that we sign all *.exe files in the zip file. There will only be one exe file. but this allows use to leave the configuration unmodified for several versions of installers.

The configurationis given as an xml file with content:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<artifact-configuration xmlns="http://signpath.io/artifact-configuration/v1">
  <zip-file>
    <pe-file path="*.exe" max-matches="unbounded">
      <authenticode-sign />
    </pe-file>
  </zip-file>
</artifact-configuration>
```

## Trusted build systems.

We use on trusted build system ** Github.com**.

We do not use any webhooks at the moment,

# unraid-zsh

An Unraid plugin that installs zsh from the official Slackware packages ([zsh](https://www.zsh.org/)).

zsh needs shared libraries, so one build cannot run on every Unraid version. The plugin holds one package for each Unraid base in `BASES` in `plugin.conf`. It installs the package for the running Unraid version, and it refuses other versions.

## Install

In the Unraid web UI, go to **Plugins > Install Plugin** and paste this URL:

```
https://github.com/dtomlinson91/unraid-zsh/raw/main/unraid-zsh.plg
```

## Release

The `release` workflow uses the shared `release-slackware` workflow in [unraid-plugin-template](https://github.com/dtomlinson91/unraid-plugin-template).
It runs every Monday, and it releases a new plugin version when a Slackware tree has a new zsh package.
To release by hand, run the workflow from the **Actions** tab.

The workflow checks the GPG signature of each Slackware package. It refuses a package that needs a newer glibc than its Unraid base has.

The plugin settings are in `plugin.conf`. The text for the Unraid Plugins page is in `description.md`.

# bluebuild

[![bluebuild](https://github.com/hyperreal64/bluebuild/actions/workflows/build.yml/badge.svg)](https://github.com/hyperreal64/bluebuild/actions/workflows/build.yml)

![My Bluebuild desktop](./screenshot.png)

- Custom images built on:
  - `ghcr.io/ublue-os/bazzite-dx-nvidia-gnome:stable`
  - `ghcr.io/ublue-os/bluefin-dx:stable`
- [Bazzite Developer eXperience](https://dev.bazzite.gg/)
- [Bluefin Developer Mode](https://docs.projectbluefin.io/bluefin-dx/)
- atop
- distrobox-assemble templates for Fedora, Ubuntu, and Void Linux, with opinionated `additional_packages`
- incus
- prometheus-node-exporter

The `ghcr.io/hyperreal64/bluebuild-bazzite:latest` image is for use on my gaming/workstation machine, while the `ghcr.io/hyperreal64/bluebuild-bluefin:latest` is for my laptop.

This is a work-in-progress: I'll be adding, removing, breaking, and fixing various things as I go along.

## Rebase from a Bazzite or Bluefin Classic installation

```bash
# Bazzite
sudo bootc switch ghcr.io/hyperreal64/bluebuild-bazzite:latest

# Bluefin
sudo bootc switch ghcr.io/hyperreal64/bluebuild-bluefin:latest
```

Reboot.

Then rebase to the signed image.

```bash
# Bazzite
sudo bootc switch --enforce-container-sigpolicy ghcr.io/hyperreal64/bluebuild-bazzite:latest

# Bluefin
sudo bootc switch --enforce-container-sigpolicy ghcr.io/hyperreal64/bluebuild-bluefin:latest
```

Reboot again to complete the installation.

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/hyperreal64/bluebuild-bazzite
```

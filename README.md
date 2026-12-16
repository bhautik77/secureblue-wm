<div align="center">

# SecureBlue-WM

**[SecureBlue](https://secureblue.dev) underneath, [Umbriel](https://noctalia.dev/umbriel) + [Noctalia](https://noctalia.dev) on top.**

[![build](https://github.com/bhautik77/secureblue-wm/actions/workflows/build.yml/badge.svg)](https://github.com/bhautik77/secureblue-wm/actions/workflows/build.yml)
[![built with BlueBuild](https://img.shields.io/badge/built%20with-BlueBuild-blue)](https://blue-build.org/)

</div>


See the [BlueBuild docs](https://blue-build.org/how-to/setup/) for quick setup instructions for setting up your own repository based on this template.

## Installation

> [!WARNING]  
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build:

- First rebase to the unsigned image, to get the proper signing keys and policies installed:
  ```
  bootc switch ghcr.io/bhautik77/secureblue-wm:latest
  ```
- Reboot to complete the rebase:
  ```
  systemctl reboot
  ```
- Then rebase to the signed image, like so:
  ```
  bootc switch --enforce-container-sigpolicy ghcr.io/bhautik77/secureblue-wm:latest
  ```
- Reboot again to complete the installation
  ```
  systemctl reboot
  ```

The `latest` tag will automatically point to the latest build. That build will still always use the Fedora version specified in `recipe.yml`, so you won't get accidentally updated to the next major version.

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/blue-build/template
```

## Credits

[SecureBlue](https://github.com/secureblue/secureblue) ·
[Umbriel](https://github.com/noctalia-dev/umbriel) ·
[Noctalia](https://github.com/noctalia-dev/noctalia) ·
[BlueBuild](https://github.com/blue-build)

## License

[Apache-2.0](LICENSE). This repository is a build recipe; the packages it
installs carry their own licenses.

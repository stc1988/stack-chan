# CI toolchain containers

The build, bundle and release workflows use the images from
[moddable-ci-images](https://github.com/stc1988/moddable-ci-images).
Stack-chan keeps Moddable **10.1.1** and Emscripten **5.0.1**:

| Jobs | Image |
| --- | --- |
| Linux smoke tests, WASM and web builds | `ghcr.io/stc1988/moddable-ci:10.1.1-simulator` |
| Module tests with cross-platform manifest preflight, ESP32 release builds and firmware bundles | `ghcr.io/stc1988/moddable-ci:10.1.1-esp32` |

Node-only checks continue to run directly on the GitHub runner with
`install-moddable: "false"`.

## Published images

Both 10.1.1 tags are published and were successfully pulled as Linux amd64
images on 2026-12-13. The verified image digests are:

| Image tag | Digest |
| --- | --- |
| `10.1.1-simulator` | `sha256:6187d05497202c7f40114399b5be9c042fe598711c6cbf016f439a087ee1db29` |
| `10.1.1-esp32` | `sha256:2b7da3d910c0224de073fe10d71ff4d43912a01b4c91474dd87b36d3f76d2565` |

Both manifests were also fetched without registry credentials. Keep both tags
publicly readable for pull requests from forks. Do not substitute
10.5.0: the WASM scripts and linker patch require 10.1.1.

To republish from a checkout of `moddable-ci-images`, build both targets using its
Dockerfile with `MODDABLE_VERSION=10.1.1`, for example:

```sh
docker build --platform linux/amd64 --target simulator --build-arg MODDABLE_VERSION=10.1.1 -t ghcr.io/stc1988/moddable-ci:10.1.1-simulator .
docker build --platform linux/amd64 --target esp32 --build-arg MODDABLE_VERSION=10.1.1 -t ghcr.io/stc1988/moddable-ci:10.1.1-esp32 .
docker push ghcr.io/stc1988/moddable-ci:10.1.1-simulator
docker push ghcr.io/stc1988/moddable-ci:10.1.1-esp32
```

Use the upstream validation jobs to verify these images before publication.
Public access is needed for pull requests from forks, without registry secrets.

## Setup responsibilities

The images supply Node 22, the SDK, Linux build tools, GTK/Xvfb and, in the ESP32
variant, ESP-IDF and its toolchains. The setup action validates the SDK version,
installs project npm dependencies, builds fontbm, installs D-Bus and applies
the existing 10.1.1 linker patch through `npm run setup:xsl`. WASM jobs also
install Emscripten; browser tests install Chromium inside their job container.
The action expects the image's default root user for apt and SDK writes.
The module-test job uses the ESP32 variant because its manifest preflight
resolves ESP-IDF headers even though the module tests themselves run on Linux.

GitHub job containers do not initialize the ESP32 image's entrypoint. ESP32
build steps explicitly source `$IDF_PATH/export.sh`. Other steps use the image's
`MODDABLE` and `PATH` directly; no `xs-dev-export.sh` is created or sourced.
All container run steps use Bash.

The setup action installs Python and unzip for Emscripten setup. The npm cache
key is computed once from the firmware lockfile, so post-job cache saving does
not recursively scan generated test directories with container-owned files.

SDK/ESP-IDF installation caches are removed. Incremental Linux build caches use
a new namespace including the SDK version, shipped build-tool hashes and linker
patch hash, so they do not reuse the former runner installation's outputs.

Release impact: **none**. This preserves SDK versions and firmware behavior;
no release note or changeset is required for the CI environment migration.

## Local container verification

On 2026-12-13, the published Linux amd64 images were run on an ARM64 Docker host
with emulation, overriding the entrypoint to match GitHub job containers.
Verification used an isolated copy of the tracked firmware and the setup
action's SDK validation, apt dependencies, fontbm build and linker patch steps.

- Both images reported Moddable 10.1.1 and completed the setup steps.
- Manifest preflight passed for all six targets in the ESP32 image. The simulator
  image lacks the ESP-IDF headers required by this cross-platform check.
- `npm run build:release:m5stack` passed in the ESP32 image, including bundle
  validation (`10.1.1+stackchan.9`, 3,779,120 / 3,801,088 application bytes).
- `npm run smoke:lin` passed in the simulator image: the app reached
  `[main] app behaviors ready` and ran for 30 seconds without startup errors.

Run the build and bundle workflows and the release candidate
checks to verify Linux tests, browser tests, all six ESP32 release targets and
release packaging.
WASM/browser tests and the remaining ESP32 release targets were not run in this
local container check.

# gdcm

Container images with the command-line tools of [GDCM](https://sourceforge.net/projects/gdcm/) (Grassroots DICOM). They convert DICOM files between transfer syntaxes, including lossless JPEG 2000 and JPEG-LS, dump and compare them, de-identify them, build DICOMDIR files and send them to a DICOM server. GDCM is compiled from its release tag on Ubuntu and Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when GDCM publishes a release and when the base image changes.

This is an unofficial build of the open source GDCM, not affiliated with or endorsed by its authors. Report problems with the image in this repository. GDCM bugs go to the [GDCM bug tracker](https://sourceforge.net/p/gdcm/bugs/) on SourceForge, and questions to the [gdcm-developers mailing list](https://sourceforge.net/p/gdcm/mailman/).

## Quick start

Compress a DICOM file with lossless JPEG 2000, and decompress it again:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/gdcm --j2k image.dcm image-j2k.dcm
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/gdcm --raw image-j2k.dcm image.dcm
```

The entrypoint is `gdcmconv`. The other tools are on `PATH`; run them with `--entrypoint`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint gdcmdump ghcr.io/randomcontainers/gdcm image.dcm
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint gdcminfo ghcr.io/randomcontainers/gdcm image.dcm
```

## Tools

| Tool | What it does |
|---|---|
| `gdcmconv` | Changes the transfer syntax: `--j2k` (JPEG 2000), `--jpegls` (JPEG-LS), `--jpeg` (JPEG), `--rle` (RLE) and `--raw` (uncompressed). These are lossless unless you add `--lossy`. |
| `gdcmdump` | Prints the attributes of a file, and with `--csa` or `--pdb` the Siemens CSA and GE protocol headers. |
| `gdcminfo` | Prints the SOP class, transfer syntax, image size and pixel format; `--md5sum` hashes the decoded pixels. |
| `gdcmanon` | De-identifies files with the DICOM Basic Application Level Confidentiality Profile (`-e`), encrypting the original values for a certificate or password, and restores them (`-d`). `--dumb` empties, removes or replaces the attributes you name. |
| `gdcmclean` | Empties, removes or scrubs attributes, public and private, chosen by tag or keyword path. |
| `gdcmdiff` | Compares the attributes of two files. |
| `gdcmimg` | Turns raw, PGM/PNM, JPEG and JPEG 2000 images into DICOM files and back, and fills regions of the pixel data. |
| `gdcmraw` | Writes the value of one attribute, or the decoded pixels with `-P`, to a file. |
| `gdcmscanner` | Prints the values of chosen attributes for every file in a directory. |
| `gdcmgendir` | Writes a DICOMDIR for a directory of files. |
| `gdcmtar` | Joins single-frame files into an enhanced multi-frame file and splits it again, and splits Siemens mosaic images into frames. |
| `gdcmxml` | Converts between DICOM and the Native DICOM Model XML of PS3.19. |
| `gdcmscu` | Sends C-ECHO, C-STORE, C-FIND, C-MOVE and C-GET requests to a DICOM server. |
| `gdcmpap3` | Converts PAPYRUS 3.0 files to DICOM. |

Each tool prints its options with `--help`; `gdcmdiff` prints them when run without arguments.

In GDCM 3.0.24 and every later release, `gdcmconv --explicit`, `--implicit` and `--deflated` write the wrong transfer syntax when they are used without `--raw`: `--explicit` writes Implicit VR Little Endian, `--implicit` writes Deflated Explicit VR Little Endian, and `--deflated` writes Implicit VR Little Endian. For images, use `--raw --explicit` or `--raw --implicit` and check the result with `gdcminfo`. For other files, change the transfer syntax with `dcmconv` from the [DCMTK image](https://github.com/randomcontainers/dcmtk).

## Using it with DCMTK

[DCMTK](https://github.com/randomcontainers/dcmtk) has no open source JPEG 2000 codec, and GDCM has no storage server. The two images work on the same directory, so decompress JPEG 2000 files with GDCM before DCMTK renders them, or receive files with DCMTK's `storescp` and convert them with GDCM:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/gdcm --raw image-j2k.dcm image.dcm
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/dcmtk toimg +on image.dcm image.png
```

## Network

`gdcmscu` is a client. Check that a server answers on port 11112, then send a file to it:

```sh
docker run --rm --entrypoint gdcmscu ghcr.io/randomcontainers/gdcm --echo --call PACS pacs.example.org 11112
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint gdcmscu ghcr.io/randomcontainers/gdcm \
  --store --call PACS pacs.example.org 11112 image.dcm
```

For C-MOVE, the server connects back to `gdcmscu` on the port given with `--port-scp`, so publish that port with `-p` and register the container's address and AE title (`--aetitle`) with the server. The connection is not encrypted; `gdcmscu` has no TLS options.

## Data files

`gdcmanon`, `gdcminfo`, `gdcmgendir` and `gdcmtar` read the module tables in `Part3.xml` from `/usr/local/share/gdcm-<major>.<minor>/XML/`. The environment variable `GDCM_RESOURCES_PATH` points them to another directory.

## What is in the image

- The GDCM tools in `/usr/local/bin`, and GDCM's shared libraries in `/usr/local/lib`, with the CharLS JPEG-LS codec, the IJG JPEG library with GDCM's lossless and 12 and 16-bit changes, and socket++, all three compiled from the copies in GDCM's source tree.
- zlib, expat, OpenJPEG for JPEG 2000, OpenSSL for `gdcmanon` encryption and the MD5 and SHA-1 hashes, libuuid and libxml2 for `gdcmxml`, all from the distro.
- The XML tables described above.

Not included: `gdcmpdf`, which needs Poppler; `gdcmpap3 --decomp-pap3`, which needs the Papyrus 3 library; the VTK tools and the Python, Java and C# bindings; the PVRG and Kakadu codecs; json-c, which only a library class uses; the documentation and man pages; and the headers and CMake files for building against GDCM. The CMake options and the `#define` lines of GDCM's `gdcmConfigure.h` are in `/usr/local/share/randomcontainers/gdcm/buildinfo`.

## Distro packages and security fixes

Ubuntu 26.04 and Debian 13 package GDCM 3.0.24 from 2024. That release lacks the fixes in GDCM 3.2.3 for the out-of-bounds reads that Cisco Talos reported in 2025: CVE-2025-48429 in the RLE decoder (TALOS-2025-2214), and CVE-2025-53618 and CVE-2025-53619 in the JPEG decoder (TALOS-2025-2210). Ubuntu has backported the fixes for CVE-2025-48429 and CVE-2025-53618 only to its Ubuntu Pro package. These images build the current GDCM release, which has all of them.

CVE-2026-3650, a memory leak when GDCM reads a file with a malformed file meta header, is still open in 3.2.11. Upstream fixed it in 3.2.6 and reverted the fix in July 2026 because it broke a test.

## Default or slim

GDCM's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a GDCM release such as `3.2.11`. `<minor>` and `<major>` are its shorter forms, `3.2` and `3`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current GDCM version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

`gdcmdump`, `gdcminfo`, `gdcmdiff` and `gdcmscanner` only read files. The other tools write their output files, so run them with the flag above. `gdcmxml -B` also writes the pixel data and other binary values to files in the working directory, named after new UIDs, and reads them back from there when it turns the XML into DICOM.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new GDCM release and are rebuilt when the base image changes. For example, an image that runs `gdcmanon` with a certificate of your own:

```dockerfile
FROM ghcr.io/randomcontainers/gdcm:slim-ubuntu@sha256:...
COPY deid-cert.pem /usr/local/share/deid-cert.pem
ENTRYPOINT ["tini", "--", "gdcmanon", "-e", "-c", "/usr/local/share/deid-cert.pem"]
```

To install distro packages, switch to `USER root` and back to `USER 1000:1000` afterwards. The entrypoint is `["tini", "--", "gdcmconv"]`. To pick up new GDCM releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/gdcm/` holds the version, the source URLs, the build options, the license files and `runtime-deps`, the list of distro packages GDCM needs at run time.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/gdcm:latest \
  --repo randomcontainers/gdcm --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/gdcm:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/gdcm
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/gdcm:latest --format '{{ json .SBOM }}'
```

GDCM is compiled here, together with the CharLS, IJG and socket++ code in its source tree, so none of them is in the SBOM and image scanners do not check them. GDCM's version is in `/usr/local/share/randomcontainers/gdcm/version` and the commit in `buildinfo` next to it.

GDCM publishes its releases as git tags, without tarballs that carry checksums or signatures, and the tags are not signed, so each version is pinned to the commit of its tag. The build clones the `v<version>` tag of [malaterre/GDCM](https://github.com/malaterre/GDCM), the GitHub mirror of GDCM's repository, and stops unless the tag points to the commit recorded in `package.yml`, so a tag that is moved after the version was picked up fails the build. The build also stops unless CMake picked the distro libraries listed above and found OpenSSL's support for password-based encryption, the tools and libraries link those libraries, and every tool reports the expected version.

## Updates

The project checks the tags of [malaterre/GDCM](https://github.com/malaterre/GDCM/tags) every 15 minutes. GDCM publishes GitHub releases for only some of its tags, so the project follows the tags. A release is picked up once its tag is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes reach the current tags.

A fix that lands in GDCM's repository after a release reaches these images only with the next release tag; the images carry no patches of their own.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  -t gdcm:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs.

## Licenses

GDCM is licensed under the BSD 3-Clause license by Mathieu Malaterre and CREATIS, see its `Copyright.txt`. Code from other projects is compiled into it under other terms:

- BSD-3-Clause: CharLS, the JPEG-LS codec, and the leak-checking code in `gdcmGlobal.h`, which comes from VTK.
- Apache-2.0: the network code behind `gdcmscu` and the streaming image reader, whose files carry a NumFOCUS header.
- IJG: the JPEG codecs, from the Independent JPEG Group's library, version 6b, and the IJG data source and destination code in `gdcmJPEGBITSCodec.hxx`.
- OFFIS: the changes that DCMTK made to the IJG library, which GDCM took over.
- Zlib: Mark Adler's `puff` inflater in `gdcminfo`, the zipstream classes by Jonathan de Halleux, and René Nyffenegger's Base64 code.
- MIT: the median cut color quantizer in `gdcmIconImageGenerator.cxx`, from LiteratePrograms.
- `LicenseRef-socketxx`: socket++, by Gnanasekaran Swaminathan and Herbert Straub, under a permissive notice of its own.

This software is based in part on the work of the Independent JPEG Group.

The license files are in `/usr/local/share/randomcontainers/gdcm/licenses/`: `Copyright.txt` and `README.Copyright.txt` from GDCM, `LICENSE.charls`, `README.ijg`, `COPYRIGHT.dcmtk`, `COPYING.socketxx`, `NOTICES`, which collects the notices at the top of the files listed above, and `Apache-2.0` and `LICENSE.vtk`, the two license texts those notices refer to, which GDCM's source tree does not include and this repository adds. The image's license label is `BSD-3-Clause AND Apache-2.0 AND IJG AND OFFIS AND Zlib AND MIT AND LicenseRef-socketxx`. `/usr/local/share/randomcontainers/gdcm/source` names the commit that was compiled. The build applies no patches. OpenSSL, OpenJPEG, libxml2, expat, zlib and the other Ubuntu and Alpine packages in the image keep their own licenses. The SBOM lists them.

DICOM is the registered trademark of the National Electrical Manufacturers Association for its standards publications relating to digital communications of medical information. The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.

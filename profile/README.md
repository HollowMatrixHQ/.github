![HollowMatrix™ — Know what’s inside. Three open-source tools for Windows.](https://raw.githubusercontent.com/HollowMatrixHQ/.github/main/HollowMatrix.png)

## Meet the tools

We’re building three Windows tools for the files you work with every day.

**HollowVis™** · Step through footage frame by frame. Check color and exposure on video scopes alongside codec, timecode and other metadata.

**HollowKrypt™** · Bundle files in a .hkrypt package or encrypt a file or message with built-in OpenPGP. Verify a signed package before unlocking it.

**HollowDisk™** · Explore a drive as a 3D city. Find the folders taking up space, then switch to a sortable table or compare duplicate files.

## HollowKrypt™ · Two encryption workflows. One unified experience.

**HollowKrypt™ Packages** keep files and folders together in a single `.hkrypt` file. The package is a TAR archive encrypted with [age](https://age-encryption.org/v1). Choose a passphrase or use the recipients’ public keys.

**Built-in [OpenPGP](https://www.rfc-editor.org/rfc/rfc9580.html)** lets you exchange encrypted files and messages with other OpenPGP users. You can also sign a finished `.hkrypt` package. No separate GnuPG installation is required.

### A screenplay review, from writer to reader

1. **Prepare the copy.** The writer uses **Copy ID** to mark a sample PDF for one reader, then bundles it with the director’s notes in `Review.hkrypt`.
2. **Sign the package.** The writer signs the encrypted file with OpenPGP and sends `Review.hkrypt` and `Review.hkrypt.sig` together.
3. **Check before opening.** The reader confirms the signing key’s fingerprint with the writer through a separate trusted channel. With **Require signature** enabled, HollowKrypt™ checks the signature against that key before unlocking the package. The reader can then preview the PDF in **Private Reader**.

**Where NIST fits.** In hybrid recipient mode, `.hkrypt` packages use ML-KEM-768 and X25519 to protect the file key. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) defines ML-KEM. Passphrase mode does not use it.

> **Windows alpha · Sample files only.** Independent security review is pending. HollowKrypt™ has no NIST certification, endorsement or FIPS 140-3 validation.

## The story behind HollowDisk™

**Conceived in 1992. Brought to life in 2026.**

In 1992, the year he graduated, Kristian Gabriel imagined flying through his hard drive as if it were a city. Files would be buildings. The biggest ones would shape the skyline. Three years later, the film *Hackers* brought a similar vision of cyberspace to the screen.

In 2026, Kristian finally flew through his own files. In HollowDisk™’s City mode, you can spot a tower from across the city, fly over to it, and see exactly what’s taking up space on your drive.

## Development notes · December 2026

- **HollowVis™** now shows a histogram and an RGB parade side by side, so you can compare exposure and individual color channels on the same frame.
- **HollowKrypt™** is in local testing with sample files. Independent security review is still pending.
- **HollowDisk™** has a sample city built from **4,215 generated files**. You can explore the city without touching files on a real drive.

Public downloads aren’t available yet.

## Why Hollow?

A hollow is a sheltered space. A drive can hold thousands of files and still leave you wondering what’s inside, where the space went or who can open them. At HollowMatrix™, we fill that gap with useful information and give you a way to keep what matters private.

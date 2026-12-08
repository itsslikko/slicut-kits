<div align="center">

# SLICUT CREATOR KITS

**Official Community Catalog for [SliCut](https://github.com/itsslikko/Slicut) Creator Kits (`.slicutpack`)**

[![Browse Kits Store](https://img.shields.io/badge/Kits%20Store-Browse%20Online-E53935?style=for-the-badge)](https://itsslikko.github.io/Slicut/kits.html)
[![Kits Count](https://img.shields.io/badge/Catalog-13%20Kits-1F232A?style=for-the-badge)](catalog.json)
[![License: CC0-1.0](https://img.shields.io/badge/Official%20Kits-CC0--1.0-1F232A?style=for-the-badge&labelColor=E53935)](catalog.json)

[Browse Online Store](https://itsslikko.github.io/Slicut/kits.html) • [Catalog JSON](catalog.json) • [How to Submit](#how-to-submit-your-kit) • [Submission Rules](#submission-rules)

</div>

---

SliCut's built-in **Community Kits Browser** and the **[online Creator Kits Store](https://itsslikko.github.io/Slicut/kits.html)** automatically read [`catalog.json`](catalog.json) from this repository so users can browse, search, verify (SHA-256), and install Creator Kits in one click.

## How to Submit Your Kit

1. **Build your kit in SliCut:**
   Open **Kits → Build Kit**, add your presets, LUTs, wipes, themes, SFX, or templates, and export a `.slicutpack` file.
2. **Host your `.slicutpack` file:**
   Upload it as a **GitHub Release asset** on your own public repository (GitHub allows up to 2 GiB per release file). Copy the direct download URL.
3. **Generate your catalog entry:**
   In SliCut's Kit Builder, click **Copy `catalog.json` Entry** — this automatically computes the exact `sha256` hash and `size_bytes`. Paste your direct download URL into `"download_url"`.
4. **Open a Pull Request:**
   Fork this repository, add your JSON object to the `"kits"` array in [`catalog.json`](catalog.json), and open a Pull Request.

Once reviewed and merged, your kit appears automatically in both SliCut's **Community Kits Browser** and the **[online Creator Kits Store](https://itsslikko.github.io/Slicut/kits.html)**.

## Submission Rules
- **Original or properly licensed assets only:** Include an accurate `"license"` field (e.g., `CC0-1.0`, `CC-BY-4.0`, `MIT`). Do not upload copyrighted music, movies, or paid LUT/font packs without permission.
- **Direct HTTPS link:** `download_url` must be a direct `https://` link to the `.slicutpack` file (no ad-wall redirects or HTML pages).
- **Valid SHA-256:** The `sha256` hash must match the hosted `.slicutpack` file so SliCut can verify integrity on download.

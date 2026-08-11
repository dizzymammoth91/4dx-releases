# 4DX Releases

Public distribution + auto-update feed for **4DX** — an AI-native 4D construction
planning tool by [Brigantium](https://www.brigantium.ai).

The source code is not public. This repo only hosts compiled installers and the
`latest.yml` auto-update manifest that the installed desktop app reads on each
launch.

## Download

**[Download 4DX →](https://www.brigantium.ai/download)**

That page always links the current installer, with the version and file size.
You can also browse every version in the
[Releases](https://github.com/Brigantium-Technologies/4dx-releases/releases) tab.
Windows 10/11, 64-bit only for now.

> **About the "Source code (zip)" and "Source code (tar.gz)" assets.** GitHub
> attaches those to every release automatically — they can't be turned off.
> They contain *this* repository, which is to say this README and nothing else.
> They are not the 4DX application source, which lives in a separate private
> repo.

## Access

4DX is in **closed beta**. Installing gets you the app, but you'll need an
invited account to sign in — on first sign-in you create your own password.

[Request access at brigantium.ai](https://www.brigantium.ai) — we're opening the
beta up in batches.

## Auto-updates

Once installed, 4DX checks this repo's Releases API on each launch. New versions
download in the background, and you're prompted to restart when one is ready.

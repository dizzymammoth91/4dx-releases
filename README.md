# 4DX Releases

Public distribution + auto-update feed for [4DX](https://github.com/dizzymammoth91/4DX) — an AI-native 4D construction planning tool.

The source code is not public. This repo only hosts compiled installers + the `latest.yml` auto-update manifest that the installed desktop app reads on each launch.

## Download

Grab the latest installer from the [Releases](https://github.com/dizzymammoth91/4dx-releases/releases) tab. Windows x64 only for now.

Access is invite-only — you'll need a `subscription_tier: beta` Supabase account to use any features after installing. Email <lynton.sutton@brigantiumengineering.com> to request beta access.

## Auto-updates

Once installed, 4DX checks this repo's Releases API on each launch. New versions download silently in the background; the user is prompted to restart when ready.

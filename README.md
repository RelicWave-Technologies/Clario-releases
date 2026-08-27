# Clario — releases

This repository holds **only the releases** of [Clario](https://github.com/RelicWave-Technologies/Clario),
a local-first meeting summary app for macOS. There is no source code here, and there never
will be — the application is built from a private repository.

## Why this exists separately

Clario updates itself, and an installed copy has to be able to download the new version
without credentials of any kind. Release assets on a private repository need a token to
download, and shipping a token inside an application means shipping a secret to everybody
who installs it. So the releases live here, in the open, and the source stays where it is.

## What each release contains

| File                              | What it is                                            |
| --------------------------------- | ----------------------------------------------------- |
| `Clario-<version>-arm64.dmg`      | what a person downloads and installs                  |
| `Clario-<version>-arm64-mac.zip`  | what an installed copy downloads when it updates      |
| `*.blockmap`                      | lets an update fetch only the bytes that changed      |
| `latest-mac.yml`                  | the update feed, with a SHA-512 for every file above  |

Every build is signed with EMIAC Technologies' Developer ID and notarised by Apple.

## Requirements

macOS on Apple silicon (arm64).

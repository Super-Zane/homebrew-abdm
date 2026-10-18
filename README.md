# Homebrew tap for AB Download Manager

This tap packages the official macOS DMGs for [AB Download Manager](https://abdownloadmanager.com/).

The scheduled GitHub Action checks the upstream GitHub release every day, downloads both official macOS assets, recalculates their SHA-256 checksums, and commits a cask update when a new release is available.

## Install

```sh
brew tap Super-Zane/abdm
brew install --cask ab-download-manager
```

## Update

```sh
brew update
brew upgrade --cask ab-download-manager
```

This is a personal tap. The application is distributed by the upstream project and may still trigger macOS Gatekeeper warnings because the upstream app is not signed and notarized.

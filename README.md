# AirDrop

AirDrop for pearOS: a fork of [Owly](https://github.com/t4t5/owly) by t4t5 (MIT licence), the project that speaks Apple's AirDrop protocol (AWDL, OWL, the AirDrop HTTPS/Bonjour exchange) from a non-Apple Wi-Fi chip.

The goal of this repository is an AirDrop that is built into the operating system, as on a Mac:

- the **AirDrop** row in the Finder sidebar and the AirDrop window, with the nearby devices shown as in macOS;
- **AirDrop** in the Share menu and in the Share sheet of every application;
- the "Allow me to be discovered by: No One / Contacts Only / Everyone" setting (Control Center and the Finder window);
- drag and drop of files onto a device, receive notifications, accept/decline, the Downloads folder for received files;
- a system daemon started by launchd with the other pearOS services, using the same preference keys and file formats as Apple (`com.apple.sharingd` and friends) where they exist.

## Status

Fork only: no change has been made yet to the upstream code. Owly today runs on Linux (Rust, `owlyd` daemon + `owly` CLI). Planned work, in order:

1. build and run the daemon on FreeBSD (the Wi-Fi monitor mode / AWDL part needs the FreeBSD net80211 stack instead of nl80211);
2. a launchd job and the pearOS service name for it (`d` repository);
3. the Finder side (`apps/finder-cocoa`): the AirDrop sidebar row and window, Share menu item;
4. the system settings and Control Center switch.

## Layout

The upstream sources are unchanged: `crates/` (the Rust workspace), `packaging/`, `hardware/` (tested Wi-Fi cards), `docs/`. The original README, with install steps and the supported-hardware table for Linux, is kept as [UPSTREAM-README.md](UPSTREAM-README.md).

## Licence and credit

Owly is copyright its authors and released under the MIT licence (see [LICENSE](LICENSE)); that licence stays on this fork, and every change we make is released under the same terms. Upstream: https://github.com/t4t5/owly.

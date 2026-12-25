---
title: Updating Umono
description: Move a site to the latest Umono release with umono upgrade.
sidebar:
  order: 3
---

Since v0.11, Umono applies patches by itself ([Automatic updates](/getting-started/automatic-updates/)). This page is about updating by hand.

`umono upgrade` moves a site to the latest Umono release. Run it in the site directory:

```sh
umono upgrade
umono restart
```

The upgrade replaces the `umono` program and `umono.json`. Your content and settings stay where they are: `umono.db`, `.env`, `uploads/` and `themes/` are not touched. The running Umono keeps running the old version until it is restarted. On the next start, Umono updates the database to the new version by itself.

After the update, look at **System → Errors** in the admin panel. The list is computed again in the background on every start, and shows any part of a page that the new version does not render.

## Sites that run as a service

If a service manager such as systemd runs your site, restart the service after `umono upgrade` instead of running `umono up` or `umono restart`:

```sh
umono upgrade
sudo systemctl restart my-site
```

Since v0.11, a new version that is started while the old process still runs waits 10 seconds for the port. Then it says that the port is in use and exits without changing anything. Stop the old process and start the site again, and the update is applied.

## Before the download

The upgrade checks three things first and stops when one fails, before anything is changed:

- **The signature.** The release must be signed with the release key of Umono ([below](#the-signature)).
- **The CLI.** A release can require a newer CLI than yours. Then [update the CLI](/getting-started/installation/#update-the-cli) and run `umono upgrade` again.
- **The installed themes.** Every Umono release supports a range of Theme API versions, and every theme is built for one of them. The CLI does not know which of your themes are active, so it checks all of them under `themes/`. When a theme is outside the range of the new release, the upgrade stops and lists the themes and the reason.

`umono upgrade --allow-theme-break` upgrades anyway and only lists the themes. An active theme among them stops working after the restart: its pages keep their content and are rendered in Umono's default look until you activate a theme that works with the new release.

## The signature

Every release of Umono since v0.11.0 is signed. The CLI has the public key built in and verifies the signature in `umono create`, `umono upgrade` and `umono theme dev`. Automatic updates do the same. You do not need to install anything for it.

A release is not installed when its signature is missing, does not verify or names another release, or when a downloaded file does not match the signed checksums. No flag skips this. The only releases without a signature are those older than v0.11.0. The CLI installs one only when you name it with `umono create --version`, and says so.

### Verify a release by hand

You can repeat the check yourself with [minisign](https://jedisct1.github.io/minisign/) and the [release key](/getting-started/installation/#the-release-key). These commands are for v0.11.0 on Linux and amd64. For another release or platform, change the version and the name of the archive. The names are on the [release page](https://github.com/umono-cms/umono/releases).

```sh
url=https://github.com/umono-cms/umono/releases/download/v0.11.0
curl -fLO $url/umono_v0.11.0_Linux_x86_64.tar.gz
curl -fLO $url/checksums.txt
curl -fLO $url/checksums.txt.minisig
minisign -V -H -P RWQGgUIoBpKgXX7FU6J2RYfPLy/XUVkGmiyh72idNzgDklCdteg1Wv8w -m checksums.txt
sha256sum --ignore-missing -c checksums.txt
```

`minisign` must print `Signature and comment signature verified` and the name of the release you downloaded:

```text
Trusted comment: release umono@v0.11.0
```

`sha256sum` must print the name of the archive and `OK`. On macOS, run `shasum -a 256` with the name of the archive instead, and compare the result with its line in `checksums.txt`.

## When the release key changes

Every release is signed since v0.11, and Umono and the CLI only accept a release signed with the key they know. If the key ever has to be replaced, a site cannot verify the new releases: it does not apply them, and the admin panel says that a release could not be verified. A new key is announced on [umono.io](https://umono.io). When it is, install the CLI again, which brings the new key, and upgrade by hand:

```sh
curl -fsSL https://umono.io/install.sh | sh
umono upgrade
umono restart
```

The same message also appears for a forged release. If no new key is announced on umono.io, do not install the release, and do not install the CLI again for it.

## Between versions

A site older than v0.10 has to move to v0.10 before it can be upgraded to the latest release: [Before v0.10](/upgrading/before-v0-10/).

Some releases change how existing content renders. Read the upgrade notes of the versions you skip: [v0.8 to v0.9](/upgrading/v0-8-to-v0-9/).

---
title: Installation
description: Install the Umono CLI, the tool that creates, starts and updates Umono sites.
sidebar:
  order: 1
---

A Umono site is managed with the Umono CLI. It downloads Umono, creates a site, starts and stops it and updates it. It is also the tool to develop themes.

If you do not want to install the CLI on your machine, you can run Umono [with Docker](/getting-started/docker/). That way is not recommended.

## Requirements

- Linux or macOS, on amd64 or arm64.
- `curl` or `wget`.

## Install the CLI

```sh
curl -fsSL https://umono.io/install.sh | sh
```

The script downloads the latest release of the CLI for your platform from [GitHub](https://github.com/umono-cms/cli/releases) and installs it as `~/.local/bin/umono`.

If `~/.local/bin` is not in your `PATH`, the script says so. Add this line to your shell configuration, for example `~/.bashrc` or `~/.zshrc`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Open a new terminal and check the installation:

```sh
umono version
```

## Verify the signature

Every release of the CLI since v0.6.0 and of Umono since v0.11.0 is signed with the release key of Umono. The signature is made with [minisign](https://jedisct1.github.io/minisign/), and the secret key is not on GitHub. Somebody who gets access to the releases on GitHub can publish a forged release, but cannot sign it.

The signed file is `checksums.txt` of the release, which holds the SHA-256 checksum of every archive.

- **The install script** always verifies the archive of the CLI with `checksums.txt`. It verifies the signature only when `minisign` is installed. Then it installs nothing when the signature is missing or does not verify. Without `minisign`, it installs the CLI and warns that the signature was not verified.
- **The CLI** verifies the signature of every Umono release it downloads, and does not need `minisign` for it ([Updating Umono](/getting-started/updating-umono/#the-signature)).

To have the script verify the signature, install `minisign` with your package manager, for example `sudo apt install minisign`, `sudo dnf install minisign` or `brew install minisign`, and run the script again. It then says `Signature verified` with the name of the release.

### The release key

This is the public key of the releases, key ID `5DA0920628428106`:

```text
untrusted comment: minisign public key 5DA0920628428106
RWQGgUIoBpKgXX7FU6J2RYfPLy/XUVkGmiyh72idNzgDklCdteg1Wv8w
```

The key is also in the [install script](https://umono.io/install.sh) and in the README of [`trust`](https://github.com/umono-cms/trust#keys), the package that Umono and the CLI verify signatures with. It is not the key of the [contracts](/themes/mirror/#verify-a-file-with-the-public-key).

### Verify the CLI by hand

You can verify a release yourself before you install it. These commands are for v0.6.0 on Linux and amd64. For another release or platform, change the version and the name of the archive. The names are on the [release page](https://github.com/umono-cms/cli/releases).

1. Download the archive, `checksums.txt` and its signature into an empty directory:

   ```sh
   url=https://github.com/umono-cms/cli/releases/download/v0.6.0
   curl -fLO $url/umono-cli_v0.6.0_linux_amd64.tar.gz
   curl -fLO $url/checksums.txt
   curl -fLO $url/checksums.txt.minisig
   ```

2. Verify the signature:

   ```sh
   minisign -V -H -P RWQGgUIoBpKgXX7FU6J2RYfPLy/XUVkGmiyh72idNzgDklCdteg1Wv8w -m checksums.txt
   ```

   It must print both lines:

   ```text
   Signature and comment signature verified
   Trusted comment: release cli@v0.6.0
   ```

   Check that the comment names the release you downloaded. A valid signature with another name belongs to another release.

3. Verify the archive with `checksums.txt`:

   ```sh
   sha256sum --ignore-missing -c checksums.txt
   ```

   It must print the name of the archive and `OK`. On macOS, run `shasum -a 256` with the name of the archive instead, and compare the result with the line of the archive in `checksums.txt`.

4. Install the CLI from the archive:

   ```sh
   tar -xzf umono-cli_v0.6.0_linux_amd64.tar.gz umono
   mkdir -p ~/.local/bin
   mv umono ~/.local/bin/umono
   ```

If a step fails, do not install the release.

## Shell completion

Since v0.4, the CLI completes its commands and arguments in bash, zsh and fish. `umono completion <shell>` prints the completion script of the shell. The install script does not set up completion and the CLI never edits your shell files: load the script yourself as below, then open a new terminal.

The script does not hold the list of commands. It asks the CLI on every completion, so it stays up to date when the CLI is updated and never needs to be generated again.

### bash

The script needs the `bash-completion` package. Without it, the script loads, but every completion fails with `_get_comp_words_by_ref: command not found`. Install it with your package manager, for example `sudo apt install bash-completion` or `sudo dnf install bash-completion`.

Then add this line to `~/.bashrc`:

```bash
source <(umono completion bash)
```

### zsh

Completion must be enabled in `~/.zshrc`. If it is not, add this line first:

```zsh
autoload -U compinit; compinit
```

Then add this line after it:

```zsh
source <(umono completion zsh)
```

zsh is the default shell of macOS, and these steps work there too.

### fish

Write the script to the completion directory of fish, which fish loads by itself:

```fish
mkdir -p ~/.config/fish/completions
umono completion fish > ~/.config/fish/completions/umono.fish
```

## Update the CLI

Run the install script again. It replaces the CLI with the latest release. If you run Umono with Docker, [refresh the image](/getting-started/docker/#refresh-the-image) instead.

Each Umono release names the oldest CLI that can install it. When your CLI is older, `umono create` and `umono upgrade` stop before they download the archive, with the error `CLI version incompatible` and the version they need. Update the CLI and run the command again.

## Next

[Create your first site](/getting-started/your-first-site/).

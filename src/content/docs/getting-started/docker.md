---
title: Docker
description: Run Umono with Docker when you do not want to install the CLI on your machine, and how to update, refresh and back up such a site.
sidebar:
  order: 5
---

This page is for those who do not want to install the Umono CLI on their machine. **It is not the recommended way to run Umono.** The recommended way is the [CLI](/getting-started/installation/): it has fewer parts to keep up to date. Since v0.11.

## Why there is no official image

Umono publishes no Docker image. With an image that contains Umono, an update is a pull of the next image, and a pull does not check your themes. A release can stop supporting the Theme API version of your active theme. The site would then come up in Umono's default look, without a warning before it.

So the Docker setup is the CLI installation in a container. You build an image on your own machine, and it contains the CLI, not Umono. Umono itself is in the site directory on your machine, as in an installation without Docker. It is updated with `umono upgrade`, which [checks the themes first](/getting-started/updating-umono/#before-the-download).

## Requirements

- Docker with Docker Compose, the `docker compose` command.
- A machine with an amd64 or arm64 processor.

Umono releases older than v0.11.0 are not supported in Docker. `umono create --version` can download one in the container, but it does not start there.

## Install

1. Create a directory and download the two Docker files of the latest Umono release into it:

   ```sh
   mkdir my-website
   cd my-website
   latest=$(curl -fsSLo /dev/null -w '%{url_effective}' https://github.com/umono-cms/umono/releases/latest)
   url=https://raw.githubusercontent.com/umono-cms/umono/${latest##*/}
   curl -fLO $url/Dockerfile
   curl -fLO $url/docker-compose.yml
   ```

   You can read them on GitHub: [`Dockerfile`](https://github.com/umono-cms/umono/blob/v0.11.0/Dockerfile) and [`docker-compose.yml`](https://github.com/umono-cms/umono/blob/v0.11.0/docker-compose.yml) of v0.11.0.

2. Build the image:

   ```sh
   docker compose build
   ```

   The build installs the latest CLI with the [install script](/getting-started/installation/#verify-the-signature) and always verifies its signature. When the signature does not verify, the build fails.

3. Create the site:

   ```sh
   docker compose run --rm cli create
   ```

   It asks for the username and password of the admin account and the port. Press Enter for port `8999`. The site is always created in the subdirectory `site`. At the end, the CLI suggests `umono up`: continue with the next step instead.

4. Start it:

   ```sh
   docker compose up -d
   ```

Open the admin panel at `http://127.0.0.1:8999/admin` and sign in. [Your first site](/getting-started/your-first-site/#write-the-home-page) shows how to go on from there.

The files in `site` belong to the owner of the directory you created, not to root.

### Another port

Docker has to publish the port that the site listens on. If you want a port other than `8999`, write it to a file named `.env` next to `docker-compose.yml` before you start the site:

```sh
echo "UMONO_PORT=9000" > .env
```

Enter the same port when `create` asks for it. This `.env` is read by Docker Compose. It is not `site/.env`, which holds the configuration of Umono.

## Run it

Run these commands in the directory of `docker-compose.yml`:

| Command | What it does |
| --- | --- |
| `docker compose up -d` | Starts Umono in the background |
| `docker compose stop umono` | Stops Umono |
| `docker compose restart umono` | Restarts Umono |
| `docker compose ps` | Shows whether Umono is running |
| `docker compose logs umono` | Shows the output of Umono |

Docker starts Umono again when it exits, and when Docker itself starts, unless you stopped it.

Use these commands wherever the documentation says `umono up`, `umono down`, `umono restart` or `umono status`. Those four do not work with a site in Docker.

### Commands of the CLI

The other commands for a site run with `docker compose run --rm cli`, without the word `umono`. They run in `site`, so give the path of a file from there. To install a theme, copy its file into `site` first:

```sh
cp ~/Downloads/umono_octavo_0.1.0.umono-theme site/
docker compose run --rm cli theme install umono_octavo_0.1.0.umono-theme
```

Then [activate it](/themes/installing-a-theme/#activate) in the admin panel.

:::caution
Stop Umono before you run `secret init` or `secret rotate`. In Docker, the CLI cannot see that the site is running and does not stop you.

```sh
docker compose stop umono
docker compose run --rm cli secret rotate
docker compose start umono
```
:::

`umono theme dev` is not supported in Docker. To develop a theme, [install the CLI](/getting-started/installation/).

## Update Umono

```sh
docker compose run --rm cli upgrade && docker compose restart umono
```

This is the same update as [without Docker](/getting-started/updating-umono/), with the same checks. It does not change the image.

[Automatic updates](/getting-started/automatic-updates/) work as they do without Docker, too. For them, your site sends [requests to GitHub](/getting-started/automatic-updates/#requests-to-github) to check for new releases: on the first start and then every 12 hours by default. You can turn the checks off in the admin panel, under **Settings → Updates**.

## Refresh the image

An update of Umono does not touch the image. The CLI, the base system and the list of root certificates, which Umono needs for secure connections, are in the image and stay as they were when you built it. To refresh them, download the Docker files of the latest release again, build the image without the cache and create the container again:

```sh
latest=$(curl -fsSLo /dev/null -w '%{url_effective}' https://github.com/umono-cms/umono/releases/latest)
url=https://raw.githubusercontent.com/umono-cms/umono/${latest##*/}
curl -fLO $url/Dockerfile
curl -fLO $url/docker-compose.yml
docker compose build --no-cache
docker compose up -d
```

- `docker compose restart` is not enough here: it starts the same container with the old image. It is only enough after `upgrade`, because the new Umono is in `site`.
- Without `--no-cache`, Docker can reuse the old steps, and the image keeps the old CLI.
- The download replaces your changes to the two files. Keep changes to the Compose file in a separate [`docker-compose.override.yml`](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/), which Docker Compose reads by itself.

Refresh the image in these cases:

- **`upgrade` says `CLI version incompatible`.** The new release needs a newer CLI. Where the documentation tells you to update the CLI or to install it again, refresh the image instead. Then run `upgrade` again.
- **The release key changed.** The admin panel says that a release could not be verified, and a new key is [announced on umono.io](/getting-started/updating-umono/#when-the-release-key-changes). Refresh the image, then update Umono as above.
- **The Docker files changed.** The [release notes](https://github.com/umono-cms/umono/releases) of Umono say so.
- **It has been a while.** Nothing tells you that the root certificates in the image are old, so refresh it from time to time, for example every few months.

## Back up

Everything that belongs to the site is in the directory `site`: the program, the database, the configuration, the uploads and the themes. Stop Umono while you copy it, so that the database does not change during the copy:

```sh
docker compose stop umono
tar -czf site-backup.tar.gz site
docker compose start umono
```

- Keep the backup on another machine. A copy on the same disk is lost with the disk.
- Keep it private. `site/.env` holds the key that decrypts the stored secrets, such as storage credentials. Without that file, the secrets in the database cannot be read.
- Media on S3-compatible storage is not in `site`. Back it up separately.

To restore the site, download the Docker files and build the image as in [Install](#install), but do not run `create`. Extract the backup next to `docker-compose.yml` instead, then start the site. If you use another port, write `.env` again as well:

```sh
tar -xzf site-backup.tar.gz
docker compose up -d
```

If there is already a `site` directory, stop Umono and move the directory away before you extract the backup. The backup contains the Umono program, so restore it on a machine with the same kind of processor.

---
title: Before v0.10
description: Move a site older than Umono v0.10 to v0.10 in a new directory, then upgrade it to the latest release.
---

A site older than v0.10 cannot be upgraded to v0.11 or later directly. `umono upgrade` stops, changes nothing and says that the database is older than Umono v0.10. Move the site to v0.10.2, the last patch of v0.10, first. From there, `umono upgrade` works as usual.

You do this by installing v0.10.2 in a new directory and copying your site into it. The old directory is not changed, so you can always go back to it.

To see the version of your site, open **Settings → About** in the admin panel. If there is no About page, the site is older than v0.10.

## Before you start

- **Update the CLI.** You need CLI v0.6.0 or later. Run the install script again ([Update the CLI](/getting-started/installation/#update-the-cli)).
- **From v0.8 or older, read what changes.** Some content renders differently since v0.9 ([v0.8 to v0.9](/upgrading/v0-8-to-v0-9/)).

## Move the site to v0.10.2

In these commands, the old site is in the directory `my-site` and the new one in `my-site-new`, next to it. Run them in the directory that contains `my-site`.

### 1. Stop the old site

```sh
cd my-site
umono down
cd ..
```

`umono down` only stops a site that was started with `umono up`. If a service manager such as systemd runs your site, stop the service instead. Check that the address of the site no longer answers before you go on: the database must not change while you copy it.

### 2. Install v0.10.2 in a new directory

```sh
umono create --version v0.10.2 my-site-new
```

The command asks for a username, a password and a port. Enter anything: the next step replaces them with those of the old site.

It also says that v0.10.2 is installed without a signature. This is expected, because releases are signed since v0.11. The download is still verified with its checksum.

### 3. Copy the site

```sh
cp my-site/umono.db* my-site-new/
cp my-site/.env my-site-new/.env
cp -Rp my-site/uploads my-site-new/
cp -Rp my-site/themes my-site-new/
cp -Rp my-site/themes-pending my-site-new/
```

Your old site may not have all of these directories. When `cp` says that `uploads`, `themes` or `themes-pending` does not exist, go on with the next command.

- **`umono.db*`** also copies `umono.db-journal`, `umono.db-wal` and `umono.db-shm`, when they are there. They belong to the database and may hold its last changes.
- **`.env`** has to replace the new one. It holds your username, your password and `UMONO_SECRET`, the key of the stored secrets, such as the credentials of a storage. They cannot be read with another key.

Everybody who is signed in to the admin panel has to sign in again.

### 4. Add `UMONO_SECRET`

Umono needs `UMONO_SECRET` since v0.8. A site that is older may not have it:

```sh
cd my-site-new
umono secret init
```

If `.env` already has a key, the command says so and changes nothing.

### 5. Start the new site

In `my-site-new`:

```sh
umono up
```

On this first start, Umono brings the database to v0.10. Open the site and sign in to the admin panel with your old username and password. Check your pages, your media and the version under **Settings → About**, and look at **System → Errors**.

## Upgrade to the latest release

Stop the site with `Ctrl+C`, or with `umono down` in another terminal. Then, in `my-site-new`:

```sh
umono upgrade
umono up -d
```

Check the version under **Settings → About** again. Since v0.11, Umono checks GitHub for new releases and applies patches by itself ([Automatic updates](/getting-started/automatic-updates/)).

If a service manager runs your site, point the service to the new directory and start it, instead of running `umono up -d`.

## Go back to the old site

Nothing in the old directory has changed. If something goes wrong, stop the new site and start the old one:

```sh
cd my-site-new
umono down
cd ../my-site
umono up -d
```

If a service manager runs your site, stop the service, point it to the old directory and start it again, instead of running these commands.

What you changed in the new site in the meantime is not in the old one.

Keep the old directory until you are sure that the new site works. Do not run both at the same time: they use the same port.

---
title: Automatic updates
description: How Umono checks for new releases and applies them by itself, what to do when an update is stuck, and how to go back to the previous version.
sidebar:
  order: 4
---

Umono checks for new releases and applies patches by itself, so security fixes reach your site without you doing anything. The settings and the status are in the admin panel, under **Settings → Updates**. Since v0.11.

## Requests to GitHub

The releases of Umono are on GitHub, so your site sends requests to GitHub while the checks are on:

- **When.** On the first start, and then every 12 hours. You can choose 6, 12 or 24 hours. When there is an update to apply, the site also downloads its files from GitHub.
- **What.** The request asks for the latest release. It carries no cookie, no address of your site, no installation ID and no version. Umono compares the versions itself. Requests of your visitors never cause one.
- **What GitHub sees.** The IP address of your server. GitHub collects it with every request ([GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)).

The Updates page shows the time of the last check and the host it went to. To stop the requests, turn off **Check for updates**. Security fixes then reach the site only when you [update it yourself](/getting-started/updating-umono/).

A site that cannot reach GitHub, for example on a network that is closed to the internet, gets no automatic updates. A [mirror](/themes/mirror/) does not change this: it serves contracts, not Umono releases. The site itself keeps working.

## Settings

| Setting | Default | |
| --- | --- | --- |
| **Check for updates** | On | When it is off, the other settings have no effect |
| **Check interval** | Every 12 hours | 6, 12 or 24 hours |
| **Apply patch updates automatically** | On | From v0.11.2 to v0.11.3, for example |
| **Apply minor updates automatically** | Off, on is recommended | From v0.11.3 to v0.12.0, for example |

**Turn on minor updates** unless you want to apply them yourself. Umono supports only the latest minor version: when v0.12 is released, v0.11 gets no more patches, security fixes included. A site that only applies patches is up to date until then, and stops receiving fixes after it. The setting is off by default to leave that step to site owners who want to take it themselves. When a newer minor version comes out, the admin panel tells you that yours is no longer supported.

A new major version, such as v1, is never applied automatically.

## How an update is applied

1. Umono downloads the release and verifies its signature and checksum. A release without a valid signature is never applied.
2. The new version is tried on a copy of the database and checks your active themes. The site keeps running and nothing in it changes.
3. If the trial passes, Umono puts the new version in place and restarts itself. The site is unreachable for a short moment.
4. If the new version cannot start, it puts the previous version back, with the database as it was before the update, and the site runs as before.

The admin panel then shows which version was applied, until you dismiss the message. The Updates page keeps the history. After an update, look at **System → Errors**: the list is computed again on every start, and shows any part of a page that the new version does not render.

## When an update is stuck

An update that is not applied shows as a warning on every page of the admin panel, with its reason. The warning cannot be dismissed. There are two cases.

### The trial did not pass

The site was not touched. Umono tries the update again at every check.

If an active theme is the reason, any of these lets the update through:

- Install a fixed version of the theme and activate it. The update is applied at the next check.
- Activate another theme. The update is applied at the next check.
- Accept that the theme breaks, and update by hand:

  ```sh
  umono upgrade --allow-theme-break
  umono restart
  ```

  The pages of that theme keep their content and are rendered in Umono's default look, until you activate a theme that works with the new version.

With any other reason, such as a failed change of the database, there is nothing to choose: the next release may fix it.

### The new version did not start

The site went back to the version it was on. Umono does not try the same version again by itself, because the attempt took the site down for a moment. It tries the next release. Once you have fixed the cause, you can try the same version yourself with `umono upgrade` and `umono restart`.

### When the warning goes away

The warning goes away when the stuck version, or a newer one, is running. This is also the case when you installed it yourself and the checks are off. After `umono upgrade`, the warning stays until you restart the site.

### A release could not be verified

This is a different warning: the signature of a new release is missing or does not verify, so Umono does not apply it. Do not install the release by hand unless [a new release key](/getting-started/updating-umono/#when-the-release-key-changes) was announced.

## Get notified

Umono sends no email about updates. To learn about a stuck update without opening the admin panel, let a monitor or a script read the status through the [Admin API](/reference/admin-api/).

## Restart after `umono upgrade`

`umono upgrade` only puts the new version in place. Until you restart the site, it stays on the old version and **automatic updates are paused**. The Updates page says that an update waits for a restart.

## From v0.10 to v0.11

v0.10 has no automatic updates, so the first step to v0.11 is by hand, with `umono upgrade` and `umono restart`. If v0.11 cannot start, the site goes back to v0.10 like after any other update, but v0.10 cannot show that this happened. After the restart, check the version under **Settings → About**.

If About still shows v0.10 and `umono upgrade` keeps saying that an upgrade is waiting for a restart, although you restarted, the way back was interrupted. Delete the file that marks the waiting update, then upgrade again:

```sh
rm .update-pending
umono upgrade
umono restart
```

## Go back by hand

Umono goes back by itself when a new version cannot start. This section is for the case that it starts, but you want the previous version or the previous database.

Umono keeps these files in the site directory:

| File | |
| --- | --- |
| `umono.previous` | The program before the last update |
| `umono.json.previous` | Its `umono.json` |
| `umono.db.previous` | The database before the last update **that changed the database**. On a site set up with v0.11 or later, an empty database until the first such update |

:::caution
Do not put `umono.previous` and `umono.db.previous` back together. Every update replaces `umono.previous`, but only an update that changes the database replaces `umono.db.previous`. The two can be from different versions, and the database can be much older than the program.
:::

:::caution
The steps below use `umono down` and `umono up`. `umono down` only stops a site that was started with `umono up`. If a service manager such as systemd runs your site, it says that Umono is not running, and the site keeps running while the next commands replace its files.

On such a site, stop the service instead of running `umono down`, and start it instead of running `umono up`. Before you touch a file, check that the site has stopped: look at the status of the service, or check that the address of the site no longer answers.
:::

### The previous program

First turn off **Apply patch updates automatically** and **Apply minor updates automatically**, or the site updates itself again at the next check. Then, in the site directory:

```sh
umono down
mv umono umono.new
mv umono.json umono.json.new
cp umono.previous umono
cp umono.json.previous umono.json
umono up
```

Use `umono up` without `-d` here. With `-d`, the output of the program is not shown, and the CLI says that Umono started even when the program does not start.

This works when the update did not change the database. If it did, the previous program does not start and says that the database is newer than the binary. Move `umono.new` and `umono.json.new` back to their old names then.

Do not go from v0.11 back to v0.10 this way. The update to v0.11 always changes the database, and v0.10 does not check for that: it starts on a database that it was not made for.

A site on the previous version misses the fixes of the new one. Turn the settings on again as soon as you can.

### The previous database

:::caution
Umono also writes `umono.db.previous` on the first start of a new site. On a site set up with v0.11 or later, the file is the empty database of that first start until an update changes the database for the first time. Do not put it back in that case: the site would lose all its content.
:::

Everything that was written to the database after the backup is lost: pages, settings and media entries. Files in `uploads/` are not touched.

Stop the site before you replace the database. Also delete the files that SQLite may have left next to it: they belong to the old database and would damage the one you put in its place.

```sh
umono down
mv umono.db umono.db.broken
rm -f umono.db-journal umono.db-wal umono.db-shm
cp umono.db.previous umono.db
umono up -d
```

Umono makes the changes of the update to this database again when it starts.

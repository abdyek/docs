---
title: Admin API
description: Read the update status of a site with a token, and get notified by Uptime Kuma, a script or another monitor.
---

The Admin API is the way for a program to manage a site, as the admin panel is the way for a person. A program sends a token that you created and can do what the scopes of the token allow. Since v0.11.

It has one endpoint: [the status of the updates](#get-_apiadminv1updates). A monitor or a script that reads it can tell you about a stuck update without you opening the admin panel.

## Create a token

1. In the admin panel, open **Settings → Admin API**.
2. Under **New token**, name the token after the tool that uses it, for example `Uptime Kuma`.
3. Keep the scope `updates:read` selected. A token needs at least one scope, and this is the only one.
4. Choose the expiry: 30 days, 90 days, 1 year or no expiry. The default is 1 year.
5. Click **Create token** and copy the token. It is shown only once: Umono stores only its hash.

A token starts with `umono_`. Give every tool its own token, so that you can revoke one without touching the others.

The page lists the tokens with their scopes, when they were created and last used, and when they expire. A token that expires in less than 14 days is marked **Expires soon**. An expired token stays in the list, marked **Expired**, until you revoke it. **Revoke** deletes a token, and it stops working at once.

## Authentication

Send the token in the `Authorization` header:

```http
Authorization: Bearer umono_…
```

The header is the only place for the token. It is not accepted in the address, where it would end up in logs, and the login of the admin panel does not work here either. Use the `https://` address of your site, so that the token is not sent in the clear.

A request that is refused gets one of these answers:

| Status | `WWW-Authenticate` | Meaning |
| --- | --- | --- |
| `401` | `Bearer` | The request has no token |
| `401` | `Bearer error="invalid_token"` | The token is unknown, revoked or expired. Create a new one |
| `403` | `Bearer error="insufficient_scope", scope="updates:read"` | The token is valid but does not have the scope that the endpoint needs, named in `scope` |

There is no endpoint without a token. That a site is stuck on an old version is useful to an attacker.

## `GET /_api/admin/v1/updates`

Returns the status of the updates as JSON, the same status as on **Settings → Updates**. Needs the scope `updates:read`. The address has no `/` at the end.

```sh
curl -H "Authorization: Bearer umono_…" https://example.com/_api/admin/v1/updates
```

```json
{
  "attention": true,
  "reasons": ["blocked"],
  "checks_enabled": true,
  "installed": "0.11.2",
  "available": "0.11.3",
  "blocked": {
    "version": "0.11.3",
    "stage": "check",
    "reason": "theme",
    "detail": "folio: …"
  },
  "minor_supported": true,
  "last_check": { "at": "2026-11-28T09:00:00Z", "host": "api.github.com", "ok": true },
  "history": [{ "version": "0.11.2", "at": "2026-11-20T09:00:00Z" }]
}
```

The status code does not tell whether an update is stuck: the answer is `200` in both cases. Look at `attention`.

| Field | |
| --- | --- |
| `attention` | `true` when you have to do something. The only field a monitor needs |
| `reasons` | Why `attention` is `true` ([Reasons](#reasons)). `[]` when it is `false` |
| `checks_enabled` | Whether Umono checks for updates. `false` when the checks are turned off, in a development build and in theme development mode |
| `installed` | The running version. `"dev"` in a development build |
| `available` | The latest release that the checks found. It can be the installed version. Absent when none was found yet |
| `blocked` | The update that is stuck ([Stuck updates](#stuck-updates)). Absent when there is none |
| `unverified_release` | The release that is not applied because its signature is missing or does not verify, as `{ "version": "0.11.3" }`. Absent when there is none |
| `restart_pending` | The update that `umono upgrade` put in place and that waits for a restart, as `{ "version": "0.11.3" }`. Absent when there is none |
| `minor_supported` | `false` when a newer minor version was found. The minor version of the site then gets no more patches |
| `last_check` | The last check for updates ([The last check](#the-last-check)). Absent before the first one |
| `history` | The updates that were applied, the newest first, each with its `version` and the time `at` which it was confirmed. `[]` when there are none |

Versions have no leading `v`. Times are in UTC. A field that is absent is left out and never `null`.

`blocked` and `unverified_release` are only given for a version newer than the running one. Once the site runs that version or a newer one, they are gone, also when you installed it yourself and the checks are turned off.

New fields, new reasons and new error values can be added to the answer. Ignore the ones you do not know. A change that breaks the endpoint would come at a new address, under `/_api/admin/v2/`.

### Reasons

| Value | Meaning |
| --- | --- |
| `blocked` | An update is stuck. The details are in `blocked` |
| `minor_unsupported` | A newer minor version was released, and this site does not get patches until it moves to it |
| `check_failing` | The checks have been failing for more than 48 hours, counted from the last successful check, or from the first failed one when none ever succeeded |
| `unverified_release` | The signature of a new release is missing or does not verify. The version is in `unverified_release` |
| `patch_available` | There is a new patch, and patches are not applied automatically on this site |
| `restart_pending` | `umono upgrade` put an update in place, and the site has not been restarted. Until then it stays on the old version and automatic updates are paused |

An applied update is not a reason, and neither are checks that are turned off. With the checks off, Umono does not learn about new releases, so `attention: false` does not mean that the site is up to date. Look at `checks_enabled` too when that matters to you.

### Stuck updates

`blocked` has the `version` that is stuck, the `stage` where it got stuck, the `reason` and a `detail`, a text for people: the name of the migration or the theme with its error, or the last lines of the error output.

| `stage` | What happened | What Umono does next |
| --- | --- | --- |
| `check` | Before it applies an update, Umono tries it without changing the site. This trial did not pass | Tries the update again at every check |
| `rollback` | The update was applied, but the new version did not start. The site went back to the version it was on | Does not try this version again by itself. It tries the next release. You can try the same version with `umono upgrade` |

| `reason` | `stage` | Meaning |
| --- | --- | --- |
| `migration` | `check`, `rollback` | A migration of the database failed |
| `theme` | `check`, `rollback` | An active theme does not pass the checks of the new version |
| `database` | `check` | The new version refused the database |
| `check_error` | `check` | The trial failed without a report |
| `check_timeout` | `check` | The trial did not finish in time |
| `startup` | `rollback` | The new version could not start |
| `crash` | `rollback` | The new version stopped unexpectedly while starting |

When the trial finds more than one problem, `reason` is `theme` only if all of them are about themes, and `detail` lists them all.

An update stuck at `check` because of a `theme` goes through once you install a fixed version of the theme or activate another one. `umono upgrade --allow-theme-break` applies it anyway, and the pages of that theme are then rendered in Umono's default look ([When an update is stuck](/getting-started/automatic-updates/#when-an-update-is-stuck)).

### The last check

`last_check` has the time `at` which Umono checked, the `host` it asked and whether the check went `ok`. A failed check also has an `error`:

| `error` | Meaning | Where to look |
| --- | --- | --- |
| `unreachable` | No answer came: DNS, the connection, TLS or a timeout | The network of the server |
| `http_error` | GitHub answered with an error. The code is in `status`. `403` and `429` usually mean a rate limit | GitHub |
| `too_large` | A file was larger than its limit | The release, or a proxy in between |
| `invalid_response` | The answer could not be used, or a file of the release is missing | The release |
| `checksum_mismatch` | The downloaded archive does not match the signed checksums. The download is corrupted, or the archive was changed | The release, or a proxy in between |
| `local_error` | Writing, unpacking or renaming files failed, for example because the disk is full | The server of the site |

```json
"last_check": { "at": "2026-11-28T09:00:00Z", "host": "api.github.com", "ok": false, "error": "http_error", "status": 403 }
```

A failed check does not affect the site. The next one tries again, and `attention` stays `false` until the checks have been failing for 48 hours.

## Monitor with Uptime Kuma

[Uptime Kuma](https://github.com/louislam/uptime-kuma) is a free monitor that you host yourself. These steps were tested with Uptime Kuma 2.5.13.

Add a monitor with these values:

| Setting | Value |
| --- | --- |
| **Monitor Type** | HTTP(s) - Json Query |
| **URL** | `https://example.com/_api/admin/v1/updates` |
| **Heartbeat Interval** | `3600`. Umono checks for updates every few hours, so once an hour is enough |
| **Json Query Expression** | `attention` |
| **Condition** | `==` |
| **Expected Value** | `false` |
| **Headers**, under **HTTP Options** | `{ "Authorization": "Bearer umono_…" }` |

Choose a notification under **Notifications** and save. The monitor is up while nothing needs your attention. It goes down when `attention` is `true`, and also when the site does not answer or the token has expired. The message of the monitor tells which: `JSON query does not pass (comparing true == false)` means `attention`, and `Request failed with status code 401` means the token.

To see the reasons in the message, use this expression with the expected value `ok`:

```text
attention ? $join(reasons, ", ") : "ok"
```

## Monitor with a script

This script needs `curl` and [`jq`](https://jqlang.org/). It prints nothing and exits with `0` when nothing needs your attention. It exits with `1` when `attention` is `true` and with `2` when it cannot read the status.

```sh title="umono-updates.sh"
#!/bin/sh
url="https://example.com/_api/admin/v1/updates"
header="$HOME/.config/umono-updates/header"

answer=$(curl -fsS --max-time 30 -H "@$header" "$url") || exit 2
attention=$(printf '%s' "$answer" | jq -r '.attention') || exit 2

case $attention in
false) exit 0 ;;
true)
	printf '%s' "$answer" | jq -r '"Umono \(.installed) needs attention: \(.reasons | join(", "))"'
	exit 1
	;;
*)
	echo "unexpected answer from $url" >&2
	exit 2
	;;
esac
```

The token is in a file of its own, so that it does not show in the list of processes. Create the file `~/.config/umono-updates/header` with this line:

```text
Authorization: Bearer umono_…
```

Make the file readable only by you, and the script executable:

```sh
chmod 600 ~/.config/umono-updates/header
chmod +x ~/umono-updates.sh
```

Then run the script every hour with cron. Add this line with `crontab -e`:

```text
0 * * * * $HOME/umono-updates.sh
```

cron mails what a job prints, if the server can send mail. If it cannot, run a command of your own when the script fails:

```text
0 * * * * $HOME/umono-updates.sh || $HOME/notify-me.sh
```

## Other monitors

Any monitor works if it can do two things:

- Send a header of your own with the request.
- Check the value of a field in a JSON answer.

A monitor that only looks at the status code sees that the site is up and that the token works, but not that an update is stuck.

## Why Umono does not notify you itself

Umono sends no email and calls no webhook about updates. It would have to connect to one more service from your server, and Umono keeps such connections to a minimum. Instead, your tool asks Umono. This means that somebody has to ask: without a monitor or a script, you only see a stuck update in the admin panel.

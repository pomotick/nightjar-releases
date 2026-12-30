# Nightjar

**Know when a domain becomes available, is about to drop or changes.** A free desktop app for Windows, macOS and Ubuntu, by [Dotily](https://dotily.com/desktop). No account needed, and your list stays on your computer.

![Nightjar's Find screen showing a scanned list of names with their status, score and ending](screenshot.webp)

## Download

| System | File | Install |
|---|---|---|
| Windows 10 or 11 (64-bit) | [nightjar-windows-amd64.zip](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-windows-amd64.zip) | Unzip and run `Nightjar.exe`. If Windows warns you, choose **More info**, then **Run anyway**. |
| macOS 12 or newer | [nightjar-macos-universal.dmg](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-macos-universal.dmg) | Drag Nightjar to Applications and open it. If macOS blocks it: on macOS 15 or newer, go to **System Settings → Privacy & Security** and choose **Open Anyway**; on 14 or older, Control-click Nightjar, choose **Open**, then **Open** again. |
| Ubuntu 24.04 or newer (64-bit) | [nightjar-linux-amd64.deb](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-linux-amd64.deb) | `sudo apt install ./nightjar-linux-amd64.deb` |

## Get started

1. In **Watch**, choose **Paste or import** and paste full domains, one per line:

   ```
   example.com
   example.net
   example.io
   ```

   In **Find**, paste a list to check it, or build names from words and endings.

2. Free has one bucket, **Default**. Choose which alerts it sends in **Settings → Alerts**. Pro adds more buckets, such as *Brand* or *Clients*, each with its own alerts.
3. Close the window. Nightjar stays in the tray or menu bar and keeps checking. On a Linux desktop without a tray, it quits instead.

To find names later, use **Filters** in **Watch**. It can search by part of a name.

## What the statuses mean

| Status | Meaning | Checked |
|---|---|---|
| Not checked yet | Added, waiting for its first check | When added |
| Unregistered | The registry has no record of it | Every hour |
| Taken | Registered | About once a week, and daily while a transfer is pending. Checked again 30 days before expiry |
| Expiring | Expires within 30 days | Every day |
| Expired | Past its expiry date, or in the auto-renew period | Every day |
| Redemption | Expired, but the owner can still restore it | Every hour |
| Pending delete | About to be released | Every hour, or every 10 minutes inside a known drop window |
| Not registrable | The registry does not allow this name to be registered | Every day |
| Can't check | No registry for this ending | Every day, in case one is added |

Waits can be up to 10% longer than these times.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Watched domains | 200 | Unlimited |
| Names waiting to be checked, at once | 500 | Unlimited |
| Saved lists | 5 | Unlimited |
| Buckets | 1 | Unlimited |
| Notifications, CSV import and export | ✓ | ✓ |
| Proxies | | ✓ |
| Price | $0 | $79 once, free updates |

Pro is not on sale yet. [Ask for it here](https://dotily.com/request-access?plan_code=desktop_pro).

## Good to know

- **Checks happen only while Nightjar is running.**
- **Some endings cannot be checked,** such as `.jp`, which offer no RDAP service.
- **"Unregistered" is not a price.** Premium or reserved names can show as unregistered, so confirm with a registrar.
- **Updates:** in **Settings → General**, choose **Check now**. On Windows and macOS, Nightjar then downloads and installs the update. On Ubuntu, it opens the download page, so install the newer `.deb` from there.
- **License check:** once you enter a license key, Nightjar sends the key, a hashed ID of your computer and its system (Linux, Windows or macOS) to dotily.com, then again once a day. It sends no domain names.
- **Your data** is in `%AppData%\Nightjar` (Windows), `~/Library/Application Support/Nightjar` (macOS) or `~/.config/Nightjar` (Ubuntu).

## Check your download

Each [release](https://github.com/pomotick/nightjar-releases/releases/latest) includes `SHA256SUMS`. Download it to the same folder, then run:

```sh
sha256sum -c SHA256SUMS --ignore-missing        # Ubuntu
shasum -a 256 -c SHA256SUMS --ignore-missing    # macOS
```

On Windows, run this and compare the result with the line in `SHA256SUMS`:

```bat
certutil -hashfile nightjar-windows-amd64.zip SHA256
```

## Help

[Report a bug or suggest an idea](https://github.com/pomotick/nightjar-releases/issues/new/choose). Reports are public, so for anything private [contact us](https://dotily.com/contact).

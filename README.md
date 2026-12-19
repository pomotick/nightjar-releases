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
3. Close the window. Nightjar stays in the tray or menu bar and keeps checking.

To find names later, use **Filters** and the name search in **Watch**.

## What the statuses mean

| Status | Meaning | Checked |
|---|---|---|
| New | Added, not checked yet | When added |
| Unregistered | The registry has no record of it | Every hour |
| Taken | Registered | About once a week, and daily while a transfer is pending. Checked again 30 days before expiry |
| Expiring | Expires within 30 days | Every day |
| Expired | Past its expiry date, or in the auto-renew period | Every day |
| Redemption | Expired, but the owner can still restore it | Every hour |
| Pending delete | About to be released | Every hour, or every 10 minutes inside a known drop window |
| Can't check | No registry for this ending | Never |

Each wait is up to 10% longer than these times, so checks never come sooner.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Watched domains | 1,000 | Unlimited |
| Names waiting to be checked, at once | 2,000 | Unlimited |
| Saved lists | 20 | Unlimited |
| Buckets | 1 | Unlimited |
| Notifications, CSV export | ✓ | ✓ |
| CSV import into Watch, proxies | | ✓ |
| Price | $0 | $49 once, free updates |

Pro is not on sale yet. [Ask for it here](https://dotily.com/request-access?plan_code=desktop_pro).

## Good to know

- **Checks happen only while Nightjar is running.**
- **Some endings cannot be checked,** such as `.jp`, which offer no RDAP service.
- **"Unregistered" is not a price.** Premium or reserved names can show as unregistered, so confirm with a registrar.
- **Updates:** in **Settings → General**, choose **Check now**. On Windows and macOS, Nightjar then downloads and installs the update. On Ubuntu, it opens the download page, so install the newer `.deb` from there.
- **Your data** is in `%AppData%\Nightjar` (Windows), `~/Library/Application Support/Nightjar` (macOS) or `~/.config/Nightjar` (Ubuntu).

## Check your download

Each [release](https://github.com/pomotick/nightjar-releases/releases/latest) includes `SHA256SUMS`. Download it to the same folder, then run:

```sh
sha256sum -c SHA256SUMS --ignore-missing                  # Ubuntu
shasum -a 256 -c SHA256SUMS --ignore-missing              # macOS
certutil -hashfile nightjar-windows-amd64.zip SHA256      # Windows: compare with the line in SHA256SUMS
```

## Help

[Report a bug or suggest an idea](https://github.com/pomotick/nightjar-releases/issues/new/choose). Reports are public, so for anything private [contact us](https://dotily.com/contact).

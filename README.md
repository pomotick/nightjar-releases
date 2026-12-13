# Nightjar

**Know when a domain becomes available, is about to drop or changes.** A free desktop app for Windows, macOS and Ubuntu, by [Dotily](https://dotily.com/desktop). No account needed, and your list stays on your computer.

![Nightjar showing a list of watched domains with their status and expiry dates](screenshot.webp)

## Download

| System | File | Install |
|---|---|---|
| Windows 10 or 11 (64-bit) | [nightjar-windows-amd64.zip](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-windows-amd64.zip) | Unzip and run `Nightjar.exe`. If Windows warns you, choose **More info**, then **Run anyway**. |
| macOS 12 or newer | [nightjar-macos-universal.dmg](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-macos-universal.dmg) | Drag Nightjar to Applications and open it. If macOS blocks it: on macOS 15 or newer, go to **System Settings → Privacy & Security** and choose **Open Anyway**; on 14 or older, Control-click Nightjar, choose **Open**, then **Open** again. |
| Ubuntu 24.04 or newer (64-bit) | [nightjar-linux-amd64.deb](https://github.com/pomotick/nightjar-releases/releases/latest/download/nightjar-linux-amd64.deb) | `sudo apt install ./nightjar-linux-amd64.deb` |

## Get started

1. Paste one name or a whole list into the box at the top:

   ```
   example.com
   example.net
   example.io
   ```

2. Put names in **buckets** (say *Brand* or *Clients*) and choose which alerts each bucket sends.
3. Close the window. Nightjar stays in the tray or menu bar and keeps checking.

To find names later, search for part of a name or registrar, or a tag such as `#shortlist`.

## What the statuses mean

| Status | Meaning | Checked |
|---|---|---|
| Available | Nobody has it registered | Every 6 hours |
| Registered | Taken | Once a day, more often near expiry |
| Expiring | Close to its expiry date | Every 2 hours |
| Redemption | Expired, but the owner can still recover it | Every 6 hours |
| Pending delete | About to be released | Every 10 minutes |
| On hold | Suspended by the registrar or registry | Every 6 hours |

You can make the checks less frequent in **Settings**.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Watched domains | 25 | Unlimited |
| Buckets | 2 | Unlimited |
| Notifications, CSV export | ✓ | ✓ |
| CSV import, SOCKS5 proxies | | ✓ |
| Price | $0 | $79 once, free updates |

Pro is not on sale yet. [Ask for it here](https://dotily.com/request-access?plan_code=desktop_pro).

## Good to know

- **Checks happen only while Nightjar is running.**
- **Some endings cannot be checked,** such as `.jp`, which offer no RDAP service.
- **"Available" is not a price.** Premium or reserved names can show as available, so confirm with a registrar.
- **Updates:** on Windows and macOS choose **Check for updates** in Settings. On Ubuntu, install the newer `.deb`.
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

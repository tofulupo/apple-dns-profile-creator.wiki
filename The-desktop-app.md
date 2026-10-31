# The desktop app

**Download profile** saves straight to `~/Downloads`, never over an existing
file (`encrypted-dns-2.mobileconfig` and so on), then offers to open it, which
hands it to System Settings for installation. The window remembers its size,
stored in `~/Library/Application Support/local.encrypted-dns.tool/`. The icon
follows light and dark mode on macOS 26 and later.

Settings has the theme, motion and **Forget on quit**, which is on unless you
turn it off.

![The Settings window of the macOS app, half in dark and half in light mode](images/desktop_settings.png)

To sign profiles with a certificate from your Keychain or a security key, see
[Signing profiles](Signing-profiles).

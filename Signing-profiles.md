# Signing profiles

Profiles from the website are **not** signed; the desktop app can sign them with
a certificate from your Keychain or from a security key like a YubiKey. An
unsigned profile installs identically; iOS and macOS just label it "Not Signed"
during installation. Signing changes that label and adds tamper protection,
nothing else.

A signature shows whether a file changed after it was signed. It doesn't show
who made it.

## Signing with a certificate

In the desktop app the Download panel offers **Signed with a certificate**: pick
a certificate that has its private key in your Keychain or on a security key,
and the profile is saved with `-signed` in its name, like
`encrypted-dns-signed.mobileconfig` (see [File names](File-names)). The app
signs it with macOS's Security framework, and the key never leaves the Keychain
or the security key. Expired, revoked and not yet valid certificates are not
listed. Opening a signed profile checks its signature, and the app asks before
loading one that was changed after signing.

## Signing with a security key

A certificate in slot 9c of a YubiKey works without extra software: macOS reads
the key itself, and the app lists the certificate as `<name> · on security key`.
The app loads no driver and doesn't talk to the key, macOS does.

- macOS asks for the key's PIN on every signature, so every Download and every
  Share asks once. That's the policy of slot 9c, not of the app.
- If the key wants a touch too, the app shows "Touch your security key when it
  blinks." while it signs.
- If the key isn't plugged in, the app keeps your choice and says "Plug in your
  security key to sign with "<name>"." Download and Share wait until the key is
  back, or until you pick **Unsigned profile**.
- Three wrong PINs lock the key's PIN. Unlock it with the key's own tool, like
  `ykman piv access unblock-pin`.

To check that macOS sees the certificate, run `security find-identity -v` with
the key plugged in. Other PIV keys, like a Nitrokey 3, should work the same way
but haven't been tested.

![The Download panel in the macOS app, signing with a Keychain certificate, half in dark and half in light mode](images/desktop_signed_profile.png)

Devices show a signed profile as "Verified" only if they trust the certificate's
issuer. A self-signed certificate shows as "Not Verified" unless it is installed
and trusted on each device.

## Create a self-signed signing certificate

- Open Keychain Access (in /Applications/Utilities/)
- In the menu bar: Keychain Access → Certificate Assistant → Create
  Certificate...
- Fill in:
  - Name: e.g. MDM Signing Cert (remember this, you'll use it as the signing
    identity)
  - Identity Type: Self-Signed Root
  - Certificate Type: Code Signing
  - Check "Let me override defaults" if you want to extend the validity period
    (default is ~1 year; 10 years is common for this)
- Click Continue through the prompts (you can skip entering an email address)
- When done, the certificate is created directly in your login keychain, no
  separate import needed

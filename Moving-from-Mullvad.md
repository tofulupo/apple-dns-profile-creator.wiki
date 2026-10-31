# Moving from Mullvad's DNS

Mullvad shuts down its public encrypted DNS on 2 November 2026, and its iOS and
macOS DoH profiles stop working then
([Mullvad's announcement](https://mullvad.net/en/blog/shutting-down-our-public-encrypted-dns-servers-and-sponsoring-quad9-instead)).
Mullvad points to Quad9.

If you installed Mullvad's profile as it came, Quad9's own profile replaces it.
This tool helps if you changed yours: Wi-Fi networks without encrypted DNS,
domain rules, interfaces or failover.

1. Drop your Mullvad profile on the Tool page. A note says when it stops.
2. Under Presets, pick Quad9 or another resolver, or enter a DoH URL. The name,
   server and addresses change, and your rules stay.
3. Save changes, then download on the Profile page.
4. Install the new profile, and remove the Mullvad one under Settings › General
   › VPN & Device Management.

What is different from Mullvad's profile:

- Mullvad signed its profile. The one from the website isn't signed, so the
  device shows "Not Signed" when installing. It works the same.
- The desktop app can sign it, but only with a signing certificate that has its
  private key in your Keychain or on a security key
  ([Signing with a certificate](Signing-profiles#signing-with-a-certificate)).
  You can
  [make a self-signed one](Signing-profiles#create-a-self-signed-signing-certificate);
  devices then show "Not Verified" unless they trust it.
- The new profile has its own ID, so the device keeps the old one until you
  remove it.
- The website can't check Mullvad's signature and says "Not checked". The
  desktop app checks it.

![The Mullvad note after loading a profile in the macOS app, half in dark and half in light mode](images/mullvad_note.png)

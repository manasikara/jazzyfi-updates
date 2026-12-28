# JazzyFi Gumroad update manifest

`releases.json` is the single public manifest for the JazzyFi macOS and Windows
Gumroad editions. Both applications read:

`https://raw.githubusercontent.com/manasikara/jazzyfi-updates/main/releases.json`

`releases.darwin` and `releases.win32` are independent. `null` means that no
buyer-facing update is announced for that platform. Keep an entry `null` until
the new build has been uploaded to Gumroad, saved, and verified as available to
buyers. A local build or an installer merely saved in a draft product is not a
published update. Do not advance one platform's entry while preparing another.

After a verified Gumroad release, replace only that platform's `null` or older
entry with a stable three-part version, a nonnegative integer build, and short
notes (at most 500 characters):

```json
{
  "version": "1.0.4",
  "build": 4,
  "notes": "Short buyer-facing release notes."
}
```

The manifest contains no installers, download URLs, license keys, customer
information, or App Store releases. Apps direct buyers to their Gumroad Library.
After pushing a change, verify the raw URL above; CDN caches can delay it.

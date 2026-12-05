# BrAiN-GEN

A deterministic password generator in a **single HTML file**.
No server, no account, no dependencies, nothing is ever uploaded. Same input + same settings = same password, every time, on every device.

**Use directly in the browser:** https://braineebug.github.io/BrAiN-GEN/BrAiN-GeN.html
or download the file and open it locally.

> **Always BW-Comp.** Every new version keeps reproducing the passwords of all older versions (v3.2 and v2.x are built in).
> Still: keep a **local backup** of the generator. It is one file, so this is easy.

> If you use BrAiN-GEN for more than your Wi-Fi router, **always use a PrivateKey** (it can be remembered in the browser, see below).

---

## How it works

You never store passwords. You type a short *Input* of your own choice (e.g. `myWifiRouter`) and your *PrivateKey*, and the generator calculates the password on the spot. Lose the device, open the page somewhere else, enter the same values, get the same password.

## Fields

| Field | Description |
|---|---|
| **What is the password for?** (Input) | Whatever you like, e.g. `myWifiRouter`. It is your own name for the account or device, it does not have to be a web address. v4 trims it and ignores upper/lower case: `MyWifiRouter` = `mywifirouter`. |
| **PrivateKey** | Your master secret. Required in v4 by default, optional in the legacy algorithms. |
| **Use PrivateKey** (v4) | Switch. Off = *shareable password* (see below). |
| **Password Length** | Default `16` in all algorithms. v4: 8–64 characters. Legacy: same behaviour as in the old versions. |
| **Counter** (v4) | Need a new password for the same site? Raise the counter instead of changing your key. Part of the Settings panel. |
| **Special Characters** | Default `1!` in all algorithms. v4: pool of symbols that may appear (digits are ignored because digits are always used, so `1!` means `!`; empty = letters + digits only). Legacy: placed around the hash like in the old versions. |
| **SecLVL2** (v2.x only) | Hash the PrivateKey before use (old v2.x option). |
| **Algorithm** | v4 (default), v3.2 (legacy), v2.x (legacy). |

The interface is available in **English and German** (EN | DE, top right). The choice is remembered.
Length and special characters are shared by all algorithms, so switching the algorithm never changes them. The Settings bar shows a lock (🔒) when a PrivateKey is active and a red ✖ when there is none (switch off or empty). Its colored dot is **red** while everything is still on the defaults and **green** once something was customized. It only shows whether the settings were changed, it does not rate their strength.

Input, PrivateKey and Algorithm are always visible. Length, special characters, Counter (v4) and SecLVL2 (v2.x) sit in a collapsible **Settings** panel that shows their current values in one line.

## Algorithms

| | Algorithm | Output |
|---|---|---|
| **v4** (current) | PBKDF2-SHA256, 600,000 iterations, HMAC-SHA256 expansion, unbiased character selection | `a-z A-Z 0-9` + your special characters, at least one of each class |
| **v3.2** (legacy) | PBKDF2-SHA256, 310,000 iterations | hex, special characters split around it |
| **v2.x** (legacy) | MD5 → (+ key) → SHA-256 → MD5 | hex, special characters split around it |

Use **v4 for everything new**. The legacy entries exist so that passwords you created earlier can always be regenerated. They reproduce the old results exactly and must never be changed.

## PrivateKey

- With a key, the password cannot be calculated by anyone who only knows the input. The strength of your passwords is then mostly the strength of your key, so choose a long one.
- **Without a key** (v4: switch off) the password is a public function of the input and the counter. That is intentional for accounts you want to share without a secret, but not for private accounts.
- **Remember PrivateKey** (opt-in): the key is stored encrypted (AES-GCM) in the browser's IndexedDB, with a non-extractable wrapping key. It is not kept as plain text. This protects against casual reading of browser data, **not** against someone using your unlocked browser profile. Do not enable it on shared or untrusted computers. Switching it off deletes the stored key immediately. While a key is remembered, the PrivateKey controls move into the **Settings** panel, so the main page only shows Input, Algorithm, Settings and Generate.

## What is stored in your browser

- Last used algorithm, the "Use PrivateKey" and SecLVL2 switches, length and special characters (no secrets)
- Optionally the encrypted PrivateKey (only if "Remember PrivateKey" is on)

The Counter and the Input are never stored. After copying, the clipboard is cleared again after 30 seconds if it still contains the password.

## Security notes

- v4 with 20 characters and symbols gives roughly 120 bits per password. The legacy algorithms output hex only (4 bits per character), so a 16-character legacy password has far less entropy.
- v2.x uses MD5 and has no key stretching, which means a weak PrivateKey can be guessed very quickly if someone ever obtains one of the generated passwords. It is kept for recovery only.
- Passwords are as strong as your PrivateKey, and the generated password is only as safe as the site that stores it.

## Version history

- **v2.x** – MD5 → SHA-256 → MD5
- **v3.x** – PBKDF2-SHA256 (310k iterations), Legacy mode for v2.x
- **v4.0** – new algorithm v4: PBKDF2-SHA256 (600k), full character set output, Counter, optional key; v3.2 and v2.x built in as selectable algorithms
- **v4.1** – English/German interface, collapsible Settings panel with red/green status, "Remember PrivateKey" (encrypted) that moves the key controls into Settings, clearer input label, compact layout. The algorithms (and therefore all passwords) are unchanged

---

(c) BrAiNee

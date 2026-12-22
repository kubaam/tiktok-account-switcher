# TikTok Account Switcher

A Chrome extension for people with more than one TikTok account: save each login once, then switch between your own accounts with one click instead of logging in again.

[![GitHub stars](https://img.shields.io/github/stars/kubaam/tiktok-account-switcher)](https://github.com/kubaam/tiktok-account-switcher/stargazers)
[![Extension version](https://img.shields.io/github/manifest-json/v/kubaam/tiktok-account-switcher)](manifest.json)
[![Last commit](https://img.shields.io/github/last-commit/kubaam/tiktok-account-switcher)](https://github.com/kubaam/tiktok-account-switcher/commits/main)

![Extension popup listing three saved TikTok accounts, with a save button and a button for adding another account](store/screenshot-1280x800.png)

Unofficial project. Not affiliated with, endorsed by, or supported by TikTok or ByteDance.

> [!WARNING]
> Saved accounts are TikTok session cookies, stored unencrypted in your browser profile. Anyone who can read that profile can use those sessions. Do not save accounts on a shared computer.

## Quick start

1. Download the zip from the [latest release](https://github.com/kubaam/tiktok-account-switcher/releases/latest) and extract it, or clone the code:

   ```
   git clone https://github.com/kubaam/tiktok-account-switcher.git
   ```

2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the `tiktok-account-switcher` folder, the one containing `manifest.json`.
4. Log in at [tiktok.com](https://www.tiktok.com/), open the extension popup and click **Uložit** (Save).

Keep the folder where it is. Chrome ties an unpacked extension's storage to its path, so moving the folder makes the saved accounts disappear from the popup.

## Usage

The popup is in Czech. This is what each control does:

| Control | Meaning | What happens |
| --- | --- | --- |
| Name field + **Uložit** | Save | Saves the logged-in account. Leave the name empty to use the detected @nickname. Saving under an existing name overwrites it. |
| Account name | Switch | Swaps the cookies and reloads open TikTok tabs, or opens TikTok if none are open. |
| **+ Přihlásit další účet** | Log in to another account | Clears TikTok cookies and opens the login page. |
| **✕** | Delete | Removes the saved account after a confirmation. |

To add a second account, save the first one, click **+ Přihlásit další účet**, log in, then click **Uložit** again. The red outline marks the active account.

## Permissions

| Permission in `manifest.json` | Why the code needs it |
| --- | --- |
| `cookies` | Read, clear and restore `tiktok.com` cookies. This is the switch itself. |
| `storage` | Keep the saved accounts and the active account name in `chrome.storage.local`. |
| `tabs` | Find open TikTok tabs, reload them after a switch, and open the login page. |
| `scripting` | Read the @nickname from the page data of an open TikTok tab. |
| `https://*.tiktok.com/*` | Limit cookie and page access to TikTok. |

## Privacy

- Cookies, account names and save dates stay in `chrome.storage.local`. The code does not use `chrome.storage.sync`.
- The extension's only direct request goes to `https://www.tiktok.com/`, to detect the nickname when no open tab provides it.
- There is no analytics code, no remote script and no developer server.
- Deleting an account in the popup removes its saved data. Uninstalling the extension removes everything it stored.

See [PRIVACY.md](PRIVACY.md) for the full policy.

## How it works

`popup.js` sends commands to the service worker in `background.js`, so closing the popup does not interrupt a switch. When you switch, the worker:

1. re-saves the current account's cookies, so refreshed tokens are kept;
2. clears all `tiktok.com` cookies;
3. restores the chosen account's cookies, skipping expired ones;
4. reloads your TikTok tabs.

## Limits and known issues

- One account is active at a time. All TikTok tabs in the browser profile share it.
- **Save before adding.** **+ Přihlásit další účet** clears the current cookies without saving them.
- **Add accounts through the extension.** If you log in to a different account directly on TikTok and then switch without saving it, its cookies overwrite the account marked active.
- TikTok decides how long a session lasts. When one expires, log in again and save under the same name.
- Nickname detection relies on TikTok's page structure. If it fails, type a name yourself.

## FAQ

**Does it store my TikTok password?**
No. It saves cookies after you log in and never reads the login form.

**It says "Nejsi přihlášen na TikTok". What does that mean?**
You are not logged in: the `sessionid` cookie is missing. Log in at tiktok.com in the same browser profile, then save again.

**Does deleting an account here log me out of TikTok?**
No. It only deletes the saved copy. To end the session, log out on TikTok.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)

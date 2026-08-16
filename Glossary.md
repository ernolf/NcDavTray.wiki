# 📖 Glossary

Every page here tries to explain its own terms where it uses them. This one collects them in one place, for when a word turns up and you would rather look it up than read the page it belongs to. Where a term has a page of its own, the entry links to it.

> [!TIP]
> **TL;DR** — Five words carry most of it. **WebDAV** is the protocol that turns a web server into a file store. The **WebClient** service is the Windows side of it. A **mount** is one drive letter pointing at one place in Nextcloud. A **server identity** is how Windows tells two logins to the same host apart. An **app password** is what you give NcDavTray instead of your Nextcloud login password.

| Term | What it means |
|---|---|
| **AES-256-CBC** | the encryption used for the password file in portable mode. The key comes from your passphrase, not from Windows, which is what lets a portable copy travel. See [[Security and privacy]] |
| **App password** | a password Nextcloud generates for one application, under *Profile → Security*. It can be revoked on its own, and your login password stays out of the picture |
| **Balloon** | the small notification the tray icon pops up when something changes. See [[The tray]] |
| **DPAPI** | *Data Protection API*, the Windows service that encrypts data for one user on one machine. Installed mode stores passwords through it, so a copied value is worthless to anybody else |
| **DPI awareness** | a program telling Windows that it scales its own window contents. Without it, Windows scales the finished window instead, and text on a high-resolution display turns blurry |
| **Explorer label** | the name Explorer shows next to the drive letter, in place of the bare network path |
| **Federated Cloud Sharing** | the section of a Nextcloud server's *Sharing* settings that holds the option deciding whether public shares are reachable over WebDAV. See [[Share links]] |
| **`files_lock`** | the Nextcloud app that adds manual file locking on the server side. See [[File locking]] |
| **HKCU** | `HKEY_CURRENT_USER`, the branch of the Windows registry belonging to the logged-in user. Installed mode keeps everything under `HKCU\Software\NcDavTray` |
| **Installed mode** | the copy in `%LOCALAPPDATA%`, with its configuration in the registry and its passwords under DPAPI. See [[Installation]] |
| **Maintenance mode** | a state a Nextcloud server can be put in, usually during an update: it answers, and says it is not serving. NcDavTray unmaps and waits rather than treating it as an error |
| **Mapping** | connecting a network path to a drive letter, so Explorer and every application treat it as a drive |
| **Mount** | one drive letter pointing at one place in Nextcloud, with everything that belongs to it: target, label, subfolder, status. See [[Mounts]] |
| **OCS API** | the Nextcloud interface for things WebDAV does not answer. NcDavTray uses it for the folder picker and its validation |
| **PBKDF2** | the function that turns a passphrase into an encryption key. It is deliberately slow — 100 000 iterations here — so that guessing passphrases stays expensive |
| **Portable mode** | the self-contained copy in a folder you pick, configuration in a JSON file and passwords in an encrypted one. See [[Installation]] |
| **Redirector** | short for the *WebDAV mini-redirector*: the Windows component that makes a WebDAV server look like a network share. The WebClient service is what runs it. See [[WebClient service]] |
| **REUSE** | a specification for stating copyright and licence per file. The repository follows it, which is what the badge in the README reports |
| **Server identity** | the exact spelling of a host inside a UNC path. Windows keeps one login per identity, and NcDavTray can offer two per host — the reason a third mount waits. See [[Server identities]] |
| **Share link** | a public link somebody sent you, ending in `/s/<token>`. It needs no account of yours. See [[Share links]] |
| **STA mode** | *single-threaded apartment*, the threading model Windows dialogs require. The launcher starts PowerShell that way, which is why the application is started through it and not by hand |
| **Start trigger** | a condition that makes Windows start a service on demand instead of at boot. When one is configured for WebClient, startup type *Manual* is enough. See [[WebClient service]] |
| **Token** | the random part at the end of a share link. It identifies the share, and it is all the mount stores of the link |
| **Tray** | the notification area next to the clock, where NcDavTray lives. See [[The tray]] |
| **UNC path** | the `\\server\share` form Windows uses for network paths. A WebDAV one carries `@ssl`, as in `\\cloud.example.com@ssl\…` |
| **Watchdog** | the loop that checks every mount, unmaps it when the server stops answering, and maps it again when the server is back. It is the reason the application exists |
| **WebClient** | the Windows service that provides WebDAV drives. It is old, its defaults are conservative, and the *WebClient tuning* tab makes them visible. See [[WebClient service]] |
| **WebDAV** | the HTTP extension that turns a web server into a file store. Nextcloud speaks it, Windows can mount it, and that combination is the whole idea of NcDavTray |
| **WinForms** | the Windows user-interface library the application is built on, part of .NET Framework and present on every Windows |

> [!NOTE]
> Numbers rather than words — 1219, 53, 1326 and the rest — are in [[Troubleshooting]], with what each one means and what to do about it.

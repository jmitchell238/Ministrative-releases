# Updating Ministrative

**Short answer:** When Ministrative says a new version is ready, click **Update now**. Your data is safe.

## Automatic update

Ministrative checks once a day for a new version. When one is ready, it tells you and shows what is new.

1. Click **Update now**. Ministrative downloads the new version and checks that the file is exactly the one posted on the Releases page. A damaged download is deleted and nothing is installed.
2. Click **Install and restart**. Ministrative closes, Windows asks for permission once (click **Yes**), and the update installs without any setup pages. Then Ministrative opens again on the new version.
3. If the update did not finish, Ministrative tells you the next time it opens. You still have the version you had before.

Ministrative never installs an older version. It never installs anything unless you click Install or turn on the setting below.

If you are on a version older than 1.1.4, update by hand once (see below). After that, the automatic update works.

## Install when you close

This is optional and off unless you turn it on. In **Settings › Notifications & Reminders**, turn on **Download updates in the background and install when I close Ministrative**. The update is then downloaded quietly and installed when you close Ministrative.

## Update by hand

1. Close Ministrative if it is open.
2. Download the new installer from the [Releases page](https://github.com/jmitchell238/Ministrative-releases/releases). It is named like `MinistrativeSetup_v<version>.exe`.
3. Double-click it. Windows shows the same warning as the first time: see [Windows will warn you first](INSTALL.md#windows-will-warn-you-first).
4. The first screen says **Update Ministrative**. Tick **I accept the License Agreement** and click **Install**. You do not need to uninstall the old version. The installer updates it in place, in the same folder.
5. Leave **Launch Ministrative** ticked and click **Finish**. A "What's New" window may show what changed.

To check your version, open **Settings** (the gear at the bottom of the sidebar), then **About**.

## Your data is safe

Your entries and settings live in a separate folder from the app (`%LOCALAPPDATA%\Ministrative`). Installing, updating, and uninstalling do not touch it. Your entries, attached files, and settings are all kept.

For extra peace of mind, export a backup first: **Settings › Backup & Export › Export Backup**.

## If something looks different

The first time Ministrative opens after an update, it may quietly adjust some of your data, for example by filling in new fields. This is normal, and you do not need to do anything. If something does not look right, email [support@ministrative.app](mailto:support@ministrative.app).

## Turn off the daily check

You can turn off the daily check in **Settings › Notifications & Reminders**. You can still update by hand at any time.

---

Back to [README.md](README.md) · [INSTALL.md](INSTALL.md) · [SUPPORT.md](SUPPORT.md)

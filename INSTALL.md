# Installing Ministrative

**On this page**

- [What you need](#what-you-need)
- [Windows will warn you first](#windows-will-warn-you-first)
- [Install](#install)
- [First-time setup](#first-time-setup)
- [Optional: the Claude helper](#optional-the-claude-helper)
- [Uninstalling](#uninstalling)

## What you need

- Windows 10 or Windows 11, 64-bit
- Administrator permission to install
- Disk space for the app and the files you attach
- No internet connection is needed to use it

## Windows will warn you first

**Every new user sees a warning once, and it is safe to continue.** The installer is not signed with a paid certificate yet, so Windows does not recognize the publisher. Depending on your Windows settings, you will see one of these.

**The "Open File - Security Warning" window.** It says "The publisher could not be verified" and "Unknown Publisher". Click **Run**.

**A blue "Windows protected your PC" box.** It has no Run button at first:

1. Click the small **More info** link under the message.
2. Check that the app is `MinistrativeSetup_v….exe` and the publisher says **Unknown publisher**.
3. Click **Run anyway**.

**Your browser may warn you too.** It may say the file "isn't commonly downloaded". In Edge, open the downloads list, click **…** next to the file, choose **Keep**, then **Show more** and **Keep anyway**.

**Why this happens:** Windows warns about any downloaded program that is not code-signed. Ministrative is free, and a signing certificate costs money every year. The warning means "Windows doesn't know this publisher yet," not "this app is harmful."

**Only download the installer from the [Releases page](https://github.com/jmitchell238/Ministrative-releases/releases).** If you got it anywhere else, do not run it.

## Install

1. Go to the **[Releases page](https://github.com/jmitchell238/Ministrative-releases/releases)** and download the newest installer. It is named like `MinistrativeSetup_v<version>.exe`.

2. Double-click the file. Click **Run** on the Windows warning (see above). When Windows asks whether to allow changes, click **Yes**.

   ![The "Open File - Security Warning" window with the Run button circled](screenshots/install/1-security-warning.png)

3. On the Welcome page, tick **I accept the License Agreement**, then click **Install**. Install stays greyed out until the box is ticked. Click the **License Agreement** link to read it first.

   You can also tick **Create a desktop shortcut**. On a first install you can click **Change install folder…** to choose somewhere other than `C:\Program Files\Ministrative`. Later updates keep the folder you already use.

   ![The Welcome page with the I accept box and the Install button circled](screenshots/install/2-welcome-accept.png)

4. Wait while it installs. It also sets up the Microsoft Visual C++ runtime that the app needs. Then leave **Launch Ministrative** ticked and click **Finish**. Next time, open Ministrative from the Start menu or the desktop shortcut.

   ![The final page with Launch Ministrative and Finish circled](screenshots/install/3-finish.png)

Your data is kept apart from the app, in `%LOCALAPPDATA%\Ministrative`.

## First-time setup

The first time you open Ministrative, a short setup asks for four things:

1. **Your profile:** your church's name, your name, and your title (for example, Pastor). These show on the dashboard.
2. **Your service schedule:** the services your church holds each week, such as Sunday Morning or Wednesday Evening. They fill the calendar on their own.
3. **A post-service check-in:** whether Ministrative should ask after each service what you preached and how many attended.
4. **An admin password:** at least 12 characters. You enter it each time you open the app. You are then given a **recovery code**. Write it down and keep it somewhere safe. It is the only way to reset a forgotten password.

You can change all of this later in **Settings**.

## Optional: the Claude helper

This is an advanced option, and most people can skip it. On the installer's Welcome page, click **Advanced options…** and tick **Install the MCP server for AI assistants**. It is off by default.

It installs a small helper program. With it, the Claude AI assistant (Claude Desktop or Claude Code) can read your Ministrative data on this computer and, with your OK, change it. Changes are previewed first, and anything it deletes goes to the Trash.

It is never installed unless you tick the box. Updates keep it if it is already installed.

## Uninstalling

Uninstall Ministrative from **Windows Settings › Apps**, or with **Uninstall Ministrative** in the Start menu. If you installed the Claude helper, the uninstaller asks whether to remove only the helper or all of Ministrative.

Uninstalling leaves your data in place. To remove it completely, delete the `%LOCALAPPDATA%\Ministrative` folder afterward.

---

Next: [UPDATING.md](UPDATING.md) · [SUPPORT.md](SUPPORT.md) · Back to [README.md](README.md)

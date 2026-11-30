# Ministrative

<p>
  <a href="https://github.com/jmitchell238/Ministrative-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/jmitchell238/Ministrative-releases?include_prereleases&label=version&color=2E5C8A"></a>
  <img alt="Status: public beta" src="https://img.shields.io/badge/status-public%20beta-orange">
  <a href="LICENSE.md"><img alt="License: free, proprietary" src="https://img.shields.io/badge/license-free%2C%20proprietary-blue"></a>
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-2E5C8A">
  <img alt="Built with Flutter" src="https://img.shields.io/badge/built%20with-Flutter-02569B">
  <a href="https://github.com/jmitchell238/Ministrative-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/jmitchell238/Ministrative-releases/total?color=2E5C8A"></a>
</p>

Ministrative was called MinistryBase until October 2026.

**A Windows app for pastors and teachers: your sermons, your calendar, and your members, on your own computer.**

Website: **[ministrative.app](https://ministrative.app)** · Download: **[Releases](https://github.com/jmitchell238/Ministrative-releases/releases)**

![The Ministrative dashboard](screenshots/01_dashboard.png)

Ministrative keeps your Sunday sermons, Sunday School lessons, Wednesday Bible studies, and newspaper articles in one searchable library. It puts your services on a calendar and keeps your church's member directory alongside them. Everything stays in a folder on your PC. There is no cloud account and no subscription.

> **Beta:** Ministrative is in public beta. Export a backup before you install a new version: **Settings › Backup & Export › Export Backup**.

## What's in this release

### The library

- Keep sermons, Sunday School lessons, Wednesday Bible studies, and articles together, each with its title, date, scripture, series, and tags.
- Search by title, scripture reference, or tag. Filter by type or tag, and save the views you use most.
- Attach the Word document, the PDF, or any other file to an entry, and mark one as the manuscript you preach from.
- Group Sunday School and Wednesday lessons into numbered series.
- Mark a message as planned before you deliver it. Entries dated in the future start out planned.

![The library](screenshots/02_library_list.png)

![An entry's details, with its notes and attached files](screenshots/04_entry_details.png)

### The calendar

- Your weekly services fill the calendar on their own.
- Add meetings, funerals, weddings, and other events.
- View the month, a week, or an agenda list, and see any day laid out hour by hour beside it. Colors tell sermons, lessons, articles, events, and services apart.
- Open a day to see, at a glance, every sermon and lesson for that day in time order, then the day laid out hour by hour.
- Choose what the calendar shows from one Show menu.
- After a service, record what you preached, the attendance, and a note.

![The calendar](screenshots/06_calendar_month.png)

![The calendar's Agenda view, a week-by-week list](screenshots/07_calendar_agenda.png)

### Members

- A directory of your congregation: phone, email, address, family, and the role each person serves in.
- Birthdays and anniversaries show on the dashboard.
- Group people into households, and see each family on one card.
- Link parents and children to see a family tree, across households and up to five living generations.
- Keep a private care log of visits, calls and cards, with follow-ups on the dashboard.
- Only want the library? Turn the calendar or Members off in **Settings › Features**. Nothing is deleted.

![A member's profile](screenshots/09_member_details.png)

![Households, one card per family](screenshots/13_households.png)

![A family tree with five generations](screenshots/14_family_tree.png)

### Light or dark

Choose light, dark, or follow Windows in **Settings › Appearance**.

![The library in dark mode](screenshots/12_library_dark.png)

### Coming later

Sermon Studio (writing in the app), bulletins, prayer requests, and teaching schedules are still being finished and are not in this release.

## System requirements

- Windows 10 or Windows 11, 64-bit
- Administrator permission to install
- Disk space for the app and the files you attach
- No internet connection needed to use it

## Installing

**Before you start:** Windows will warn you that the installer is from an unknown publisher. That is expected and safe; see [Windows will warn you first](#windows-will-warn-you-first) below.

1. Go to the **[Releases page](https://github.com/jmitchell238/Ministrative-releases/releases)** and download the newest installer, named like `MinistrativeSetup_v<version>.exe`.

2. Double-click the file. Windows shows a security warning. Click **Run** (or **More info**, then **Run anyway**, as described below). Windows then asks whether to allow the app to make changes; click **Yes**.

   ![The "Open File - Security Warning" window with the Run button circled](screenshots/install/1-security-warning.png)

3. **Welcome:** tick **I accept the License Agreement**, then click **Install**. Install stays greyed out until the box is ticked. Click the **License Agreement** link if you want to read the full license first.

   You can also tick **Create a desktop shortcut**, or click **Change install folder** to put Ministrative somewhere other than `C:\Program Files\Ministrative`. When you update later, the installer keeps the folder you already use.

   ![The Welcome page with the I accept box and the Install button circled](screenshots/install/2-welcome-accept.png)

4. **Finish:** wait while it installs (it also sets up the Microsoft Visual C++ runtime the app needs). Then leave **Launch Ministrative** ticked and click **Finish**. Later, open Ministrative from the Start menu (or the desktop shortcut).

   ![The final page with Launch Ministrative and Finish circled](screenshots/install/3-finish.png)

By default the app installs to `C:\Program Files\Ministrative`. Your data is kept separately, in `%LOCALAPPDATA%\Ministrative`.

## Windows will warn you first

**Every new user sees a warning once, and it is safe to continue.** The installer isn't signed with a paid certificate yet, so Windows doesn't recognize the publisher. Depending on your Windows settings, you will see one of these:

**The "Open File – Security Warning" window** (pictured in step 2 above). It says "The publisher could not be verified" and "Unknown Publisher". Click **Run**.

**Or a blue "Windows protected your PC" box.** It has no Run button at first:

1. Click the small **More info** link under the message.
2. Check that the app is `MinistrativeSetup_v….exe` and the publisher says **Unknown publisher**.
3. Click **Run anyway**.

**Why it happens:** Windows warns about any downloaded program that isn't code-signed. Ministrative is free, and a signing certificate costs money every year. The warning means "Windows doesn't know this publisher yet," not "this app is harmful."

**Only download the installer from the [Releases page](https://github.com/jmitchell238/Ministrative-releases/releases).** If you got it anywhere else, don't run it.

Your browser may also say the file "isn't commonly downloaded". In Edge, open the downloads list, click **…** next to the file, choose **Keep**, then **Show more** and **Keep anyway**.

## First-time setup

The first time you open Ministrative, a short setup asks for:

1. **Your profile:** your church's name, your name, and your title (for example, Pastor). These show on the dashboard.
2. **Your service schedule:** the services your church holds each week, such as Sunday Morning or Wednesday Evening. They fill the calendar on their own.
3. **A post-service check-in:** whether Ministrative should ask after each service what you preached and how many attended.
4. **An admin password:** you enter it each time you open the app. You are then given a **recovery code**. Write it down and keep it somewhere safe. It is the only way to reset a forgotten password.

You can change all of this later in **Settings**.

## Updating

From version 1.1.4 on, click **Update now** when Ministrative says a new version is ready, then **Install and restart**. Ministrative downloads and checks the update, installs it, and opens again. You can also download the newest installer and run it over the old version. Either way, you do not need to uninstall first, and your data is kept. See [UPDATING.md](UPDATING.md).

Ministrative checks once a day for a new version and tells you when one is ready. You can turn this off in Settings, Notifications & Reminders. New versions are posted on the [Releases page](https://github.com/jmitchell238/Ministrative-releases/releases).

## Your data and backups

- Everything you enter, plus your attached files and settings, lives in `%LOCALAPPDATA%\Ministrative` on your PC.
- Each save keeps a dated backup, and Ministrative holds the 10 most recent for each data file.
- **Settings › Backup & Export** exports your whole library, attached files included, as one password-protected backup file. You can import it again on this PC or a new one.

## Uninstalling

Uninstall Ministrative from **Windows Settings › Apps**, or with **Uninstall Ministrative** in the Start menu. Uninstalling leaves your data in place. To remove it completely, delete the `%LOCALAPPDATA%\Ministrative` folder afterward.

## Reporting a problem

Ministrative is in beta, so reports help a lot. If something goes wrong:

1. In Ministrative, open **Settings** and choose **Report a Problem** (or click **Send report** if the app offers it after an error).
2. Describe what you were doing, then click **Create report**. The app saves a small zip file and opens an email for you to attach it to. Use **Preview what's included** to see exactly what is in it. It never includes your sermons, members or prayer requests.
3. Send it. If no email program opens, send the file to [exception.reports@ministrative.app](mailto:exception.reports@ministrative.app) from any email.

For questions, ideas, or a problem the app can't report itself, email [support@ministrative.app](mailto:support@ministrative.app). Please include your version number (**Settings › About**) and, if you can, a screenshot.

## Privacy

Your sermons, calendar, and members stay on your computer. Ministrative contains no analytics, advertising, or tracking, and it does not send your content anywhere. It checks GitHub once a day for updates, and error reports are only sent if you choose to send them from your own email. See [PRIVACY.md](PRIVACY.md).

## License and cost

Ministrative is free for everyone: for personal use and for pastors and churches of any size. It is built for small churches, and new features are planned around their needs. Ministrative is proprietary software. See the [Terms of Use](https://ministrative.app/terms.html), [LICENSE.md](LICENSE.md) and the full [license agreement](EULA.md) shown during installation.

## Contact

- Help and bug reports: [support@ministrative.app](mailto:support@ministrative.app)
- Privacy questions: [privacy@238apps.com](mailto:privacy@238apps.com)
- Licensing: [james@238apps.com](mailto:james@238apps.com)

---

[ministrative.app](https://ministrative.app) · Made by [238 Apps](https://238apps.com)

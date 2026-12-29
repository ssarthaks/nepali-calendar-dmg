# Patrobar: Nepali Calendar for Mac and Windows

**Patrobar** (पात्रोबार) puts today's Bikram Sambat (BS) date in your Mac's menu bar or the Windows
system tray, with Government of Nepal public holidays, festivals and tithi one click away. Free,
private and offline.

Website: **[nepali-calendar.sarthaksharma.com.np](https://nepali-calendar.sarthaksharma.com.np/)**
· [Patrobar for Mac](https://nepali-calendar.sarthaksharma.com.np/mac)
· [Patrobar for Windows](https://nepali-calendar.sarthaksharma.com.np/windows)

<p align="center">
  <a href="https://nepali-calendar.sarthaksharma.com.np/home"><img src="https://nepali-calendar.sarthaksharma.com.np/popup-light.png" width="300" alt="Patrobar's calendar in English, light mode: 26 Kartik 2083 with tithi, English dates and upcoming Nepal holidays"></a>
  &nbsp;&nbsp;
  <a href="https://nepali-calendar.sarthaksharma.com.np/home"><img src="https://nepali-calendar.sarthaksharma.com.np/popup-dark.png" width="300" alt="Patrobar's calendar in Nepali, dark mode: कात्तिक २६, २०८३ with tithi, English dates and upcoming Nepal holidays"></a>
</p>

This repository only hosts the downloads (see [Releases](../../releases)). The source code is not
public.

## Install

### Mac

**Homebrew**

```bash
brew install --cask ssarthaks/tap/patrobar
```

**Or download the DMG**

[Download the latest version for Mac](../../releases/latest/download/Patrobar.dmg), open it and drag
**Patrobar** into **Applications**.

One download for Apple Silicon and Intel Macs. Requires macOS 11 Big Sur or later.

### Windows

[Download the latest version for Windows](../../releases/latest/download/Patrobar-Setup.exe) and run
it. It installs for your user only, so it needs no admin rights. Requires Windows 10 or 11 (64-bit).

## Update

On Windows, install updates from Settings, or run the latest installer again.

On a Mac, from version 2.2.0, Patrobar updates itself: it checks once a day, a dot appears on the
popup's Settings button, and **Settings → Pro & About → Update & Relaunch** installs the new version.
Updates are signed and verified before they are installed. You can also check now from the same
place, or turn the daily check off.

On version 2.1.2 or earlier, update once by hand: `brew upgrade --cask patrobar`, or download
the latest DMG above and replace the app in **Applications**. Your settings are kept. See
[Releases](../../releases) for what's new in each version.

## Features

- **Menu bar date (Mac)** in Nepali or English: day and month, weekday, full date, tithi, BS and AD, or
  your own layout, as plain text or in a frame, with or without the icon.
- **System tray (Windows)**: hover over the icon for today's Nepali date, click it for the calendar.
- **Month calendar** with AD dates, public holidays, festivals and every day of Dashain and Tihar.
  Click a day for its date, tithi and events.
- **Upcoming events and holidays** with a countdown ("Tomorrow", "in 4 days"), and a converter
  for BS → AD, AD → BS, ages and the days between two dates.
- **My events on Nepali dates**: birthdays, anniversaries and shraddha that repeat every year on
  their BS date (or, with Pro, on a tithi), shown in the calendar, the Events tab and the widgets.
  Five are free.
- **Your district's holidays**: choose your district and its local holidays (Indra Jatra, Fagu
  Purnima…) count as days off.
- **Search** with ⌘F (Ctrl+F on Windows) in Nepali or English, keyboard controls, a shortcut to open the calendar
  from anywhere, a month and year picker, and copying any date.
- **Calendar file**: save a year's holidays, festivals and your events as an .ics file for
  Calendar or Google Calendar.
- **For Nepalis abroad**: the time in Nepal in the popup and the menu bar, and sunrise and sunset
  for any district.
- **Five desktop widgets**: Today, a Month calendar you can browse and click, Upcoming events,
  Briefing and Year.
- **Year at a glance**: all twelve months of a Bikram Sambat year on one page, with filters.
- **Daily briefing**: today's date, tithi, schedule, reminders and coming holidays.
- **Workdays and leave**: working days by month and long weekends.
- **Your own calendars (Mac)**: events from the Mac's Calendar app and reminders with a due date on
  their Nepali dates, from every account on your Mac, including **Google Calendar** (add your
  Google account in System Settings → Internet Accounts), iCloud and Outlook. Turn it on in
  Settings → My calendars. Read-only: Patrobar never changes your calendars.
- **One-click updates** from Settings.
- Light and Dark, opens at login, works offline. No account, no ads, no tracking.

<p align="center">
  <a href="https://nepali-calendar.sarthaksharma.com.np/nepali-calendar-widgets"><img src="https://nepali-calendar.sarthaksharma.com.np/desktop-widgets.png" width="720" alt="Patrobar's desktop widgets: Upcoming holidays, the month of कात्तिक २०८३ and a Today card with the date and tithi"></a>
</p>

<p align="center">
  <a href="https://nepali-calendar.sarthaksharma.com.np/home"><img src="https://nepali-calendar.sarthaksharma.com.np/year-at-a-glance.png" width="720" alt="Year at a glance in Patrobar: the twelve months of Bikram Sambat 2083 with holidays, festivals and personal events marked"></a>
</p>

## First launch

**Mac:** Patrobar isn't notarized by Apple yet, so the first time you open it macOS asks you to confirm.
Open **System Settings → Privacy & Security**, click **Open Anyway** next to the Patrobar
message and confirm. You only do this once per version. Then click the date in your menu bar.

**Windows:** Patrobar isn't signed with a paid certificate yet, so SmartScreen may warn you about a
new version. Click **More info → Run anyway** if you downloaded it from here or from the website.

To check a download, compare its SHA-256 with `SHA256SUMS.txt` in the release:

```bash
# Mac
shasum -a 256 ~/Downloads/Patrobar*.dmg
```

```powershell
# Windows
Get-FileHash "$HOME\Downloads\Patrobar-Setup.exe" -Algorithm SHA256
```

## Pro

Nearly everything above is free. **Patrobar Pro** (NPR 299, one time, for life, on any two computers,
Mac or Windows) adds
reminders (holidays, festivals, your events and a morning summary), events by tithi and more than
five of your own events, twelve colour themes, each in light and dark or following macOS (Himalaya, Lali Gurans, Phewa,
Mustang, Everest Night, Terai Sunset, Tihar Lights, Dhaka, Chitwan, Rara, Jacaranda and Barkha),
the upcoming Ekadashi, Purnima and Aunsi list, and popup customisation (card opacity, accent
colour, size and more). To get a licence key, use the
[contact form](https://www.sarthaksharma.com.np/contact),
[LinkedIn](https://www.linkedin.com/in/ssarthaks/) or email ssarthakxd@gmail.com.

---

© 2026 [Sarthak Sharma](https://www.sarthaksharma.com.np/). All rights reserved. Patrobar is free to
download and use; Pro features need a licence. Not an official government calendar and not
endorsed by the Government of Nepal.

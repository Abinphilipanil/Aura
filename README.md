# Aura 0.2 · Abin’s personal planner

This is a personal test build for Android and Windows x64. You can use either app locally with no account. Both start with an empty planner. Open **Settings → Explore sample planner** to try it with fictional entries. Select **Open my planner** to return. Sample edits are temporary.

[Open the private web planner](https://aura-planner-8f0cb7.vivacioushoney4.chatgpt.site). The web planner, Android and Windows each keep separate local data until optional Google sync is configured.

## Getting started

1. **Android** — Open Aura-0.2.apk on your phone. This is a privately signed APK, outside Google Play. Review it before installing. Android 8+ and a current Android System WebView are required. Use Settings → Enable reminders to allow event notifications. Open Aura again after a restart to restore alarms. The next 100 timed events can alert about ten minutes before they start. Android may delay alarms. A new event less than ten minutes away has no advance alarm.
2. **Windows** — Open Aura-0.2.exe on 64-bit Windows with Edge installed. It is a portable, unsigned program. It starts a local server at 127.0.0.1 on port 43728 and opens Edge in an app window. It uses your browser profile for storage. If Edge is missing it tries the default browser. Keep the window open for alerts and sync. The server stops about four minutes after its last request. Reopen the launcher if the server stops. No Windows service is installed.
3. **Preview** — Open Aura-Preview.html in a modern browser for an interactive sample. This separate file uses its own storage. Use the installed apps for day-to-day work. Keep security protections enabled if your device blocks a build. You can review the source or use the browser preview instead.
4. **First test** — Add a task. Then choose Add new → Event, give it a time and duration, and save. The Schedule tab lets you navigate by week and date. A repeat creates separate entries, each edited independently. Recurrence options cover a week or four weeks.

## Talk to Aura

Tap the microphone or use Alt+A while the window is active. Ask Aura also accepts text. Voice recognition uses your Android speech provider or your desktop browser. Availability and privacy depend on that provider, which may process audio online. Try Win+H in the desktop text field if browser speech input fails. Spoken replies use the device voice. There is no wake word or continuous recording.

Try these English commands.

- “What’s my schedule today?”
- “What are my tasks?”
- “Remind me to revise OS tomorrow at 7 PM”
- “Find 60 minutes free tomorrow”
- “Move revise OS to tomorrow at 5 PM”

The assistant uses rules. Simple, dated routine reminders can save immediately as 30-minute events. Ambiguous requests, recognized high-stakes keywords, conflicts and moves open an editor. Verify dates, titles and times before approving. A move requires a unique match. Availability covers 6 AM to 10 PM and checks Aura events plus any recently synced primary calendar busy times. Task-only entries have no timed reminder. Aura sends no messages, invitations or emails. There is no learning model, unattended rearrangement or guarantee that every deadline will be found. Keep critical alerts independently.

## WhatsApp on Android

You can now select text in any Android app offering Share and choose Aura. In your real planner, this opens Review for confirmation. You can also paste text directly. Neither path requires notification access. The Android settings page displays the current notification access status.

1. In **Settings → WhatsApp**, enter exact chat or group notification titles, one per line. Save the selection. Empty selection disables new capture.
2. Tap **Notification access** and review the Android permission. Android grants broad notification visibility. The app code filters for the personal WhatsApp package and configured titles, then English scheduling keywords. If Android restricts this permission, use **Review → Paste message**.
3. Send yourself a test message containing “Meeting tomorrow at 6 PM” from an allowed chat. Check **Review**. Matching previews are queued locally, up to 80 before import. The app checks on resume and while open. Group formatting, muted chats, hidden previews, language and Android settings can cause missed or repeated suggestions. Relative dates are interpreted when imported. Always check them.
4. Approve, edit or dismiss the suggestion. Raw WhatsApp notes stay on the phone. Approved titles and times are synced if you enable Google. Titles may contain parts of a message. Edit them before approving. Revoke notification access in Android settings to stop listening. No chat history is accessed.

## Optional Google setup for both devices

Use a personal Google account, the same project on both devices, automatic device clocks and India time. This step creates an Aura calendar only when you run setup. The included integration has been tested with simulated services only.

1. In Gmail, create a label named **Aura**. Label a harmless test email. You can add a Gmail filter to label placement or college mail automatically.
2. In [Google Apps Script](https://script.google.com/), create a private standalone project. Under Project Settings, enable **Show appsscript.json manifest file in editor**. Replace its content with google/appsscript.json. Replace Code.gs with google/Code.gs. Save. The manifest enables the advanced Gmail and Calendar services. If using a custom Cloud project, enable both APIs there as well.
3. Review the code and scopes. The read-only Gmail permission covers the mailbox, although the query uses only the Aura label. Calendar permissions cover calendars created by this app and availability. Select **setup** and run it once. Authorize only if comfortable. The script creates an Aura calendar, then checks Gmail and availability. Refresh Project Settings and find the generated **key** under Script Properties. Keep it private.
4. Choose **Deploy → New deployment → Web app**. Execute as yourself. For this pairing method, access must be **Anyone** (including anonymous requests). This exposes a public endpoint protected by the generated key. Anyone who obtains both the URL and key can read your synced planner, labeled email excerpts and busy times, and change Aura calendar entries. Keep the project private. If this access option is unavailable or unacceptable, stay in local mode. Never send the key in chat.
5. Copy the deployment URL ending in /exec. In Aura Settings, enter that URL and the key, then select **Save & sync**. Repeat on the other device. Start with one harmless timed event. Confirm it appears on the Aura calendar and the other device. Verify the labeled email in Review. If setup fails, check permissions, deployment version, URL, network and account policy. Changes stay local on failed sync.
6. **Disconnect** clears the local connection and cached busy times. It retains planner items and does not erase remote copies. To revoke access everywhere, archive the deployment. To replace a compromised key, delete the key property and run setup again. You can delete the calendar and script separately in your Google account.

**Sync behavior** — Both devices exchange tasks and events through private script properties when online, on launch, on resume and about every two minutes while visible. The newest timestamp for each item wins. Google Calendar is a one-way mirror for timed entries. Edit them in Aura. Manual edits in Google Calendar do not flow back. Deleting mirrored entries directly in Google can cause sync errors. Reminders may duplicate if both Android and Google notifications are active. Primary-calendar availability covers the next 31 days. The last 15 labeled messages from the past 14 days supply subject lines and snippets. Pending suggestions stay local until approved or dismissed. The script is designed for a small planner and limited by Apps Script storage and quotas. Sync requests over 600 records including deleted records are refused. This version has no bulk archival feature.

**Storage** — Local browser/WebView data, notification previews and pairing settings are stored in your device profile without additional application encryption. Synced items and deletion markers are stored in your own Apps Script project. Clearing app/browser data or uninstalling can erase unsynced items. The private test signing key is excluded from this distribution. A build signed with another key requires removing the original Android installation first. Preserve important data before doing so.

## Source and checks

The UI is plain JavaScript, CSS, local vector artwork, Manrope and Lucide. License files are included. Serve the web folder with a local static server for development. Run the Google simulation from this directory with `node tests/google.cjs`.

Build the Windows launcher from this folder with Go 1.24 or newer. In PowerShell run `$env:GOOS="windows"`, `$env:GOARCH="amd64"`, then `go build -trimpath -ldflags="-H windowsgui -s -w" -o Aura.exe main.go`.

For Android use Android SDK 35, build tools 35 and JDK 17+. The included build-android.sh uses a signing keystore you own. Keep that keystore private. The delivered APK was compiled with Eclipse ECJ 3.38, Android SDK tools and a fresh private signing key. The Windows and Android binaries have not been exercised on physical devices.

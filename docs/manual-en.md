# Ninetifac AI: user manual (alpha)

Windows only for now. Mac version: coming later. [ภาษาไทย](manual-th.md)

> **We do NOT collect any driver data.** Your logs, laps, telemetry and project files stay on your computer and belong to you. We only collect anonymous app-usage events (which screens and features are used, and errors) and your licence and sign-in info.

## 1. Download and install

1. Open the [latest release](https://github.com/AthosLab/ninetifac-app/releases/latest) and download `NinetifacAI-Setup-<version>-x64.exe`. (On a Windows on ARM PC, download the `arm64` one.)
2. Run it. Because the alpha is not code-signed yet, Windows SmartScreen may show "Windows protected your PC".
   - Click **More info**.
   - Then click **Run anyway**.
3. Read and accept the alpha terms. The installer does not need administrator rights. It installs into `%LOCALAPPDATA%\Programs\Ninetifac AI` and adds a Start menu shortcut. A desktop shortcut is optional (tick the box).
4. Leave "Start Ninetifac AI" ticked and click Finish.

Optional: check the download. In PowerShell run `Get-FileHash .\NinetifacAI-Setup-<version>-x64.exe` and compare with `SHA256SUMS.txt` on the release page.

Installing also makes `.nfl` project files open with Ninetifac AI when you double-click them.

## 2. Sign in and your licence

- Click **Sign in with Google**. Your browser opens; sign in with the **same Google account you used on the alpha form** (the site gives your account a licence the moment you apply).
- Alpha licence: one person, one computer at a time, access until **31 December 2026**. You get Bench (all dashes), Corners and Training. **AI features are coming later**; AI Coach and the AI analysis of corners show "AI features are coming soon".
- The app needs the internet to start. While it is running it checks in with the Ninetifac server regularly. If it cannot reach the server for **1 hour**, it locks and shows **Reconnect to continue**. Your work is kept. Reconnect (or press **Try now**) and it unlocks by itself. After 2 minutes offline a banner counts down the time left.
- If you sign in on a second computer, the app asks you to take over from the first one.
- To sign out, open **Account** (bottom left) and choose Log out.

![Sign in](images/signin.png)

## 3. Projects

A project keeps all your sessions in order (Track, then Date, then Car, then Session) with your driver profile on top.

- **Create a project.** On first launch you see "Create your project first": enter a project name, your name, your experience, whether you drive sim, real car or both, and optionally your home track. Click **Create project**.
- **Save and open.** Projects are `.nfl` files that you keep wherever you like. Use **Save**, **Save as...** and **Open...** (or File menu). Recent projects are listed. Double-clicking a `.nfl` file opens it in Ninetifac AI.
- Your projects never leave your computer.

![New project](images/project-new.png)

## 4. Importing logs

Click **Upload log** (bottom left). Choose where the data is from, drop the file or pick it, check the track, date and session name, then click **Save and analyse**.

Supported formats:

| Source | File |
|---|---|
| Assetto Corsa (MoTeC) | `.ld` |
| RaceBox | CSV |
| RaceChrono | CSV v3 (comma separated) |
| VBOX | `.vbo` |
| AiM | `.xrk` |
| Ninetifac log | `.nflog` / `.nfl` |

iRacing `.ibt` files cannot be read yet. If a file does not open, the app tells you why (for example an unsupported export). You can only compare laps from the same car on the same track.

![Import a log](images/import-log.png)

## 5. Bench

Bench is where you look at laps side by side.

- **Screens and dashes.** Each screen (for example "Screen 1 - Driving" and "Screen 2 - Vehicle") is a set of dashes: track map, speed, throttle and brake, time delta, G diagram, gear and more.
- **Compare laps.** Choose **Laps: X vs Y** to pick the two laps. **Compare** shows both; **Focus** shows one. The track map colours show where you gain or lose time.
- **Playback.** Use play, restart, the speed buttons (0.5x to 4x) and the Lap / 10 s / 5 s / 1 s window, with Distance or Time on the axis.
- **Edit layout.** Click **Edit layout** to add a dash, remove one (the x), or move one (arrows). **Reset** restores the screen.
- Some track dashes (real track map, elevation, navigation) are part of your licence.

![Bench](images/bench.png)
![Edit layout](images/bench-edit-layout.png)

## 6. Corners

Corners finds each corner from where you slow down and shows a breakdown for the two laps: brake point, speed at braking, peak brake, minimum speed, apex, gear, throttle point, exit speed and time in corner. Pick a corner on the left; the map and the speed, throttle and brake charts zoom in (double-click a chart to reset). You can add your own comment for each corner. AI feedback arrives in a later version.

![Corners](images/corners.png)

## 7. Overall

Overall is a track browser: search by name, filter by country, and open a track to see its layout with numbered corners. The weather panel shows the conditions at the track. **Near me** finds tracks around you (Windows asks permission to use your location; it is optional).

![Overall](images/overall.png)

## 8. Settings

Open Settings from the menu. You can choose the graph background (black with grid, or panel colour), the colours of lap A and lap B, and the graph time frame. Settings are saved in your profile on your computer.

## 9. Sending feedback

Use **Help, then Send feedback** (or the Feedback button). Choose Bug, Idea or Other, write your message (up to 4,000 characters), and optionally give a star rating. The app adds only the app version, your Windows version and the screen you were on. **Do not paste your lap data into it.** There are no screenshots or attachments. Every message is read.

![Send feedback](images/feedback.png)

## 10. AI features

AI Coach and AI corner analysis are not part of the alpha. They show **AI features are coming soon**. When they arrive, they will send corner data to a server for analysis, and we will ask for your consent first.

![AI coming soon](images/ai-coming-soon.png)

## 11. Updating and uninstalling

- **Update:** download the newer installer from the [releases page](https://github.com/AthosLab/ninetifac-app/releases/latest) and run it. It replaces the old version and keeps your settings and projects.
- **Uninstall:** Windows Settings, Apps, Installed apps, Ninetifac AI, Uninstall. This removes the program and the `.nfl` association. **Your data stays** in `%APPDATA%\Ninetifac` (settings, profile, recent files); delete that folder yourself if you want it gone. Your project `.nfl` files are wherever you saved them.

## 12. Troubleshooting

| What you see | What to do |
|---|---|
| "This account doesn't have a Ninetifac licence" | Sign in with the Google account you used on the alpha form, or apply at the Ninetifac website. Log out and try again. |
| "Your Ninetifac licence has expired" | Alpha access ended on 31 December 2026. |
| Needs internet / "couldn't reach the site" | The app must be online to start and every hour. Check your connection and press Retry or Try now. |
| Reconnect to continue | You were offline for over 1 hour. Reconnect; nothing is lost. |
| Windows says the app is unrecognised | Normal for the unsigned alpha: More info, then Run anyway. |
| Sign-in window does not open | Check your default browser, then press Try again. A firewall that blocks `127.0.0.1` can stop the sign-in finishing. |
| The app closes unexpectedly | A crash report is written to `%TEMP%\NinetifacAI-crash.log`. Send us the text through Help, Send feedback (it contains no lap data, but check it first). |
| A log will not open | Check the format table above and export again; RaceChrono needs CSV v3. |

Where things are: program in `%LOCALAPPDATA%\Programs\Ninetifac AI`, your data in `%APPDATA%\Ninetifac`, the queue of anonymous usage events in `%LOCALAPPDATA%\Ninetifac\events`.

## 13. Privacy in one paragraph

We do **not** collect any driver data: no logs, laps, lap times, telemetry, GPS, track or car names, file names or paths, comments, or screenshots. We collect anonymous app-usage events (which screens and features are used, import format and file-size range, and errors with file paths removed), your licence and sign-in info (Google email and your device), and the feedback you choose to send.

## 14. Contact

Kanyachan Aekkomchodthana, founder: [Facebook](https://www.facebook.com/kanyachan.aekkomchodthana.77/) or [Instagram](https://www.instagram.com/job_lifestyle/), or Help, Send feedback inside the app.

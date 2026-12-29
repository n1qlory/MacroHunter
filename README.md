[README.md](https://github.com/user-attachments/files/36973602/README.md)
# MacroHunter

A macro checker for Minecraft screenshares. It looks for mouse macros, auto clickers and macro scripts on a Windows PC, and shows where each one was found and when it last ran.

Made by n1qlory. Version 1.2.

> Only use it on a player's PC with their permission, and record the whole check.

## What you need

- Windows 10 or 11, 64-bit
- Windows PowerShell 5.1, which comes with Windows (PowerShell 7 does not work)
- Administrator rights

There is nothing to install. The command below downloads the script from GitHub. After that, MacroHunter does not use the internet.

## How to run it

1. Press Start, type `powershell`, right-click **Windows PowerShell** and choose **Run as administrator**.
2. Paste this and press Enter:

```powershell
powershell -ExecutionPolicy Bypass -Command "Invoke-Expression (Invoke-RestMethod 'https://raw.githubusercontent.com/n1qlory/MacroHunter/main/MacroHunter.ps1')"
```

3. Click **Scan** or press F5. A full scan can take a few minutes.

`Bypass` only applies to this one run. It does not change the PC's settings.

**Staff:** this command looks like the fileless scripts you search for in a check. It stays in the clipboard and in PowerShell's memory, so do your clipboard and PowerShell checks first, or note that this one is yours.

### Without the link

Download `MacroHunter.ps1` to your Downloads folder and run this in the same admin window:

```powershell
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Downloads\MacroHunter.ps1"
```

## What it finds

| Type | Examples |
|---|---|
| Mouse software macros | Logitech G HUB and Gaming Software, Razer Synapse 2 to 4, Corsair iCUE, SteelSeries GG, Bloody / A4Tech |
| Macro programs | AutoHotkey (also renamed or compiled), AutoIt, OP Auto Clicker, TinyTask, other auto clickers |
| Scripts | AutoHotkey, AutoIt, Logitech Lua, Python, PowerShell, batch, VBScript, Cronus |
| Java | Java auto clickers and Minecraft macro mods |
| Deleted or renamed files | Macro files and tools still listed in the USN journal, the Recycle Bin or old BAM entries |
| Hardware | Mice unplugged since the PC started, Arduino-type boards, the Interception driver |

For other mouse brands, it lists macro files it cannot read. Open the brand's own app to check those.

## The tabs

| Tab | What it shows |
|---|---|
| Summary | The result, every source found, and whether each check worked |
| Macros | Macros saved by mouse software, with their steps |
| Running | Macro tools that are open now, and starts seen in PcaSvc memory |
| Files | Macro files and programs on the PC |
| BAM, Prefetch | Programs that ran, and when |
| Amcache | Programs Windows has recorded. This does not prove they ran |
| Journal | Macro files that were deleted or renamed |
| Deleted BAM | BAM entries that were removed |
| Devices | Mice, input boards and input drivers |
| Live test | Checks clicks as they happen |

Click a row to see its details. **Export CSV** saves every row to a file.

## What the results mean

- **Red number on a tab:** a macro or macro tool was identified, or a macro file was deleted since the PC started.
- **Amber mark on a row:** only a lead, such as a matching name or a script that only presses keys. Never ban on this alone.
- **Failed on the Summary page:** something could not be read. The line says what it was. Check that part by hand.

Having a macro is not the same as using it. Look at **Last run** and **This boot**, then follow your server's rules.

## Live test

Macros saved on the mouse itself leave no file on the PC, so a scan cannot see them. Use this test for those.

1. Open the **Live test** tab and click **Start test**.
2. The player presses every mouse button once, one second apart.
3. The player clicks fast for 15 seconds.
4. Close the mouse software completely and do the test again.

The player has to click with their own hand. Clicks sent through AnyDesk count as software clicks.

Look for:

- clicks sent by a program
- timing that is too even for a hand
- one press that gives several clicks
- a button that shows up as a different button

A worn mouse can double-click on its own, and drag clicking can be very fast. Watch the player's hand before you decide.

## What it can miss

No tool finds every macro. MacroHunter can miss:

- macros saved on the mouse, if you skip the live test
- macros with random timing, in the live test
- packed or protected programs with an unknown name
- macros that only exist in a brand's cloud account
- a second device, such as a KMBOX, that looks like a normal mouse

A clean result only means nothing was found in the places it checked.

## Privacy

- Nothing is uploaded.
- It looks at file names on every drive, but only opens programs, scripts, jars, macro files and mouse software settings.
- It searches the memory of Explorer and PcaSvc for program and script paths.
- The live test only records clicks inside the test area. While the test runs, it also shows keys pressed in its own window, because some mouse macros type keys.
- It makes temporary copies of some system files and deletes them afterwards.
- An exported CSV can contain file paths and script text, so do not share it outside the check.

## Problems

| Message or problem | What to do |
|---|---|
| Run this in PowerShell as administrator | Open PowerShell with **Run as administrator** |
| Use Windows PowerShell, not pwsh | Open **Windows PowerShell**, not PowerShell 7 |
| 404: Not Found | The link is wrong, or the repository is private or renamed |
| The file does not exist | Only for the download method. Check the folder and the name. Browsers often save a second copy as `MacroHunter (1).ps1` |
| Antivirus blocks it | It reads other programs' memory, which antivirus may not like. Do not turn antivirus off on a player's PC |
| An old version opens | GitHub can take a few minutes to serve a new upload. The version is in the top bar |

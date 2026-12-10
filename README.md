<p align="center">
  <img src="assets/logo.png" width="110" alt="MTA logo">
</p>

<h1 align="center">MTA for Revit</h1>

<p align="center">
  Electrical tools for Autodesk Revit: arrange panel circuits, size cables and breakers, transfer circuits,<br>
  fill room names, renumber elements and clean up drafting, all from one MTA tab.
</p>

<p align="center">
  <a href="https://github.com/mohtarekwork/MTA-releases/releases/latest"><b>⬇ Download the latest version</b></a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">All updates</a>
  &nbsp;·&nbsp;
  <a href="#contact">Contact</a>
</p>

---

## What MTA does

| Ribbon group | Tool | What it does |
|---|---|---|
| **Circuits** | Arrange Circuits | Re-orders the circuits of your panel schedules by any rule (load, length, any parameter), balances the phases, adds spares and spaces, and shows a preview that looks like the Revit schedule before anything changes. |
| | Circuit Design | Sizes breakers and cables per circuit: current, derating from the installation conditions, voltage drop. Uses real catalogue data (Alfanar, Elsewedy, Riyadh Cables) and writes the results to circuit parameters. |
| | Circuit Contents | Writes what each circuit feeds onto a circuit parameter, for example "3 single socket, 2 duplex". |
| | Transfer Circuits | Moves circuits between two panels by drag and drop, with loads per phase, free slots and problems shown before you apply. |
| **Fixtures** | Room Fill | Fills room name and number on fixtures from the architectural link. |
| | Renumber | Numbers elements in the order you click them, with prefix and suffix. |
| | Get Elements | Finds untagged, undimensioned, unpowered, unhosted or duplicated elements in the view and highlights them. |
| **Drafting** | Fillet | Rounds corners of detail lines, one by one or all in the view. |
| | Cut Wire | Adds a cut symbol where wires cross: at a crossing, between two points, or for all wires in the view. |
| **MTA** | Settings · License · About | Your defaults, your licence, and the update check. |

Every tool that changes the model shows a preview first, makes its changes as one undo step (Ctrl+Z undoes all of it) and skips elements another user owns; most tools can also save an Excel report.

## Requirements

- Windows 10 or 11, 64-bit
- Autodesk Revit 2024, 2025, 2026 or 2027
- Your email: new users get a **free 3-month trial** (on 1 PC) the first time they sign in. After the trial, contact me for a licence (see [Contact](#contact)).

## Install

1. Download **MTA-Setup-x.y.z.exe** from the [latest release](https://github.com/mohtarekwork/MTA-releases/releases/latest).
2. Close Revit.
3. Run the setup. It installs for your Windows user only, so **no administrator rights are needed**.
   - Windows may show "Windows protected your PC" because the setup is not code-signed yet: click **More info**, then **Run anyway**.
4. Tick the Revit versions that should get MTA (the versions found on your computer are already ticked).
5. Open Revit and open a model: MTA appears as its own tab. If Revit asks whether to load MTA, choose **Always Load**.

## Updates

- In Revit: **MTA › About** tells you whether a newer version exists and opens its download page.
- Every update is listed in **[CHANGELOG.md](CHANGELOG.md)** and published under [Releases](https://github.com/mohtarekwork/MTA-releases/releases), with its own setup file.
- To update, close Revit and run the new setup. Your settings and your sign-in are kept.

## Uninstall

Windows **Settings › Apps › Installed apps › MTA for Revit › Uninstall** (or Start menu › MTA for Revit › Uninstall MTA).
Your settings in `%APPDATA%\MTA` are kept, so a later reinstall keeps your licence.

## Contact

Questions, licences or a problem to report:

- Email: [moh.tarek.work@gmail.com](mailto:moh.tarek.work@gmail.com)
- LinkedIn: [linkedin.com/in/moh-tarek29](https://www.linkedin.com/in/moh-tarek29/)

When you report a problem, **MTA › About › Copy details** puts your MTA and Revit versions on the clipboard: paste them into your message.

---

<sub>This page holds only the MTA setup files and release notes. © Moh Tarek. Revit is a trademark of Autodesk, Inc.; MTA is not made or endorsed by Autodesk.</sub>

# MTA updates

Every MTA version, newest first. Each one has its setup file under [Releases](https://github.com/mohtarekwork/MTA-releases/releases).

<!-- new versions go below this line -->

## 1.5.0 (2 January 2027)

- **Please update if you have version 1.4.0.** There, Model Cleaner > Wipe for handover could wipe the model that was open, so please do not use it in 1.4.0. From this version on it always works on a copy and never on the open model.
- **New: Why Hidden?** (MTA tab, Views). Select an element in your model or in a linked model, choose a view, and read every reason why it is not visible there, how sure each one is, and how to solve it. "Prove it with Revit" tries it out without changing the model.
- The word **More** is back at the top of the pages: it opens a longer explanation.
- **Circuit Design**: the voltage drop is worked out for the power factor of each circuit; before, the power factor printed in the maker's table was used for every load. Two-pole circuits between two phases use the line voltage.
- **Circuit Design** shows the power factor of each circuit and says how much higher the voltage drop can be when Revit only gives 1.00. The fault current at a panel that is fed by two phases is worked out between these two phases; before, it was too low.
- **Circuit Design** gives no result where something is not known: no voltage drop without a length, and no size when the maker's table ends before your temperature, soil, depth or grouping. The reason stands beside it.
- **Single Line Diagram** reads the cables that Circuit Design wrote, also several cables in parallel, and "1,250 A" is 1250 A. The limits of harmonics for even orders were corrected to IEEE 519-2022; the values come from notes of two manufacturers about this standard, so please compare them with the standard itself. Every supply in the Live view has its own line pattern, and "Wide drawing" gives the drawing the whole width.
- **Wipe for handover** also makes copies of workshared models, and it no longer stops with "a serious error" when everything is selected.
- **Model Cleaner** offers only text styles, dimension styles, types and materials that Revit itself says nothing uses, and it keeps line styles that Revit's settings or the cells of a schedule use. Unused line styles are no longer selected at first, because Revit does not tell add-ins about every use.
- **Room Fill** takes the room of the phase of the view, and finds rooms in models whose levels are measured from the survey point.
- **Hangers**: Update follows a tray that was moved inside a stack and changes the number of tiers, re-spacing keeps the other kinds of hanger, and demolished floors and walls are not used.
- **Cable Tray Sections**: Update keeps what you added to the view.
- **Excel Tables** goes on updating when you cancel closing the model.
- **Sheet, View and Panel Schedule Manager**: "Show it" goes to the cells that need a look, one by one. Changed and wrong cells are marked with a bar and a frame, not only with a colour. "Excel out" and "Excel in" are now called "Export to Excel" and "Import from Excel".
- **Clash Manager** shows the two elements in red and blue.
- **Faster**: placing and updating hangers, Excel Link, Smart Filter, Circuit Contents, Dimension Elements, Host to Walls, Floors and Ceilings, Clash Manager with several tests, Model Cleaner and Workset Manager.
- **Easier to read**: darker teal buttons, clearer outlines of boxes, one kind of number circle in all pictures, and clearer icons for hangers, openings, Excel Tables and Settings.
- **Cancel in a workshared model** now takes back everything in View Manager, Sheet Manager, Panel Schedule Manager, Family Manager, Excel Link, Excel Tables and Place Hangers. Before, new names and deleted views could stay in the model. MTA borrows these views first; they stay borrowed until you synchronize or relinquish. When the central model is busy at that moment, a change can still stay, so please look at the names after Cancel.
- When Revit takes a change back, MTA says so in every tool.
- In the small windows that stay open, F1 opens the guide and the Delete key no longer reaches the model.


## 1.4.0 (29 December 2026)

- **New: Builder's Work** (Cable Tray): openings for cable trays in walls, floors, roofs and ceilings, also those of linked models. MTA looks in the open view, in views you select, in the whole model or at selected trays, and makes openings in walls only, floors only, or all together. Trays that lie close together get one opening. Update Openings tells what changed and puts it right, Delete Openings takes them away. Every opening knows its number, size, height, grids, fire rating and trays: as tags, dimensions, a Revit schedule, an Excel report and an elevation of each wall.
- **New: Panel Schedule Manager** (Electrical, Circuits): every board with its panel schedule, template, sheet and place in one table. Make the schedules that are missing, update the ones whose template was changed, put them on new or existing sheets, as many as fit, and take templates from another model.
- **New: Sets Manager** (Views): the print sets of Revit in one window. Make, copy, rename and delete sets, put their sheets in your own order, make one set for each discipline or revision at once, or the same sets as in another model.
- **New: Single Line Diagram** (Electrical): draw a board, several boards or the whole project on a drafting view, from the circuits of your model or without any Revit data. Drag parts onto the diagram, connect them to Revit, and update the view later. A live view shows what has power when a breaker opens or a supply fails. Short circuit, protection, motor start and harmonics are calculated from the numbers you give. These calculations are new: the responsible engineer must check and approve the results before they are used for real work.
- **New: Clash Manager** (Coordination): find clashes inside Revit with ready-made electrical tests or your own, open each one in a 3D box, and keep status and comments in a clash file.
- **New: Navisworks Report** (Coordination): read a clash report of Navisworks and see every clash in Revit.
- **New: Excel Tables** (Data): schedules, drafting views and legends from Excel, with the look of the sheet. They follow the Excel file when you save it.
- **New: Sheet Manager** (Views): every sheet with its views and revisions in one table, in the window or in Excel.
- **New: Drawing Clashes** (Drafting): find tags, texts and dimension numbers that lie on each other, and move them to a free place.
- **View Manager** is made anew: names, scales, templates, view sets and any parameter in one table, plans for all levels, template transfer and view ranges.
- **3D Box around linked elements** (Views): click an element in a linked model, and the 3D view opens at once, cut around that element.
- **Dimension Elements**: easier choices, one dimension for each family, no overlaps, and a note that names the missing link.
- **Windows that stay open** beside Revit have their own button in the taskbar.
- **Dark theme**: all words are easy to read now.
- Many fixes, among them: windows that stopped in Revit 2024, dates and numbers in every country, and damaged files.


## 1.3.1 (24 December 2026)

- **Update without closing Revit**: press Update now in About, and MTA downloads, checks and installs the new version while Revit stays open. It starts the next time you open Revit. If you have 1.3.0 or older, please run the setup once; it no longer needs Revit closed.
- **New: Dimension Elements** (Drafting): dimension chains for sockets, switches, lights and other elements in floor and ceiling plans, from walls and structure in this model or in linked models.
- **New: Align Tags** (Drafting): tags and text notes in a column, a row, on both sides, or with one edge lined up, with tidy leaders. A quick button does it without a window.
- **New: Change Scale** (Drafting): change the scale of views and keep the tags, texts and dimensions in place, or repair views whose scale was changed before.
- **New: Total Length** (Data): add up detail lines, model lines, cable trays and conduits, with a table on the drawing that can be refreshed.
- **New: 3D Box** (Views): drag a rectangle in a plan, section or elevation, or select elements, and your own 3D view opens, cut to that part.
- **New: Host to Walls, Host to Floors, Host to Ceilings** (Fixtures): give electrical elements the right host, also in linked models. The elements keep their ID, circuit and tags. These tools are brand new: please try them first on a copy of your model, with a few elements.
- **Export Sheets from files**: export sheets of models that are not open, even with no model open in Revit.
- **Align Views** has a new page, Grid ends: every grid end gets the same distance from the crop border.
- **Cable Tray Sections**: up to 50 sections, realistic trays and cable ladders, supports, and round or sector-shaped conductors.
- **Circuit Design**: parallel cables, the earth cable, the demand load of panels and the short circuit along the cables.
- **Excel Link** stays open beside Revit, writes everything that is free when a colleague owns some elements, and can add ; after each element ID.
- **Easier windows**: clear steps, one layout for all windows, a category list with groups and search, readable text boxes in the dark theme, F1 help, and pictures in the tooltips. Highlight several rows and click one check box to change them all.
- **Profiles**: windows keep nothing between runs unless you save a profile. The Excel report is a check box that is not selected at first.
- Many fixes: decimal numbers typed with a comma, fixtures whose wall was deleted in a link, devices with two power connections, damaged Excel reports, and clearer messages when Revit undoes a change.


## 1.3.0 (18 December 2026)

- **New: Cable Tray Sections** (Cable Tray panel). Save the blank MTA Cable Tray Sizing workbook, fill your tray sections and cables in Excel (up to 32 sections at one time), then MTA draws each tray section at 1:5 in drafting views: real multi-core and single-core cables, numbered, with every gap, diameter, tray width and height dimensioned, and each section kept as one group.
- Cable tables drawn in drafting views with the workbook's columns (number of cables, diameters, weights, number of earth cables), the tray width needed with spare, the selected tray, loads and the cable height check, plus an optional summary table of all sections.
- Four clear steps: Data from Excel, Drawings and sheet, View names, Check and create. Put each drawing with its table beside it or in separate views, one section per view or as many as fit your title block (its size is read from the model), and see a picture of how each view will be filled before you press Create. Views made before can be updated in place.
- **Smart Filter**: choose model elements or annotations in views, one at a time. Fixes for read-only models and views that cannot list elements.
- **Excel Link**: numbers are always shown and written in metric units (lengths in millimetres). Value rules were removed. An unfinished filter now gives a clear message instead of an error, older files exported in other units are not read in the wrong unit, and the buttons at the bottom no longer get cut off.
- Many small fixes for workshared models, read-only models and files that cannot be read.


## 1.2.2 (16 December 2026)

- **New Smart Filter**: the window opens at once and no longer reads the model first. Model categories and annotation categories (text notes, tags, dimensions and more) are in two separate lists, and elements are read only after you press Next.
- **Annotation rules**: filter by Text value, View and Sheet, for example text notes that contain ******.
- **Go to**: open the view of an annotation, zoom to it and step through the results with a small Previous / Next bar. Select, Isolate, Hide and 3D view work on model elements.
- **Cleaner hanger families**: the new hanger families no longer carry any MTA text.
- **Timing log**: tool run times are written to a small log file to help find slow tools.
- User guide updated with the new Smart Filter pictures.


## 1.2.1 (16 December 2026)

- **Faster on big models**: finding existing hangers (Update and Delete hangers), Cut wire all, Excel Link export and the shared-parameter list do less work, and long result tables in Get Elements, Model Cleaner, Model Warnings and Excel Link now fill in one go.
- **Tidier inside**: unused code and leftovers from older versions were removed. Nothing changes in how the tools look or work.
- Place hangers no longer regenerates the model for every hanger just to write its log line.


## 1.2.0 (15 December 2026)

- **New: Circuit Rooms** (Circuits menu): writes the room name and number of each circuit's fixtures onto the circuit. You choose what happens when a circuit's fixtures are in different rooms. Preview, one undo step and an Excel report.
- **Model Health now gives a grade**: a percentage with a letter (A to D), a bar for each group, a "Fix these first" list and the grade of the last run. New checks: serious warnings, purgeable items, CAD drawings inside families, images, elements far from the origin, views without a template, unused view templates and filters. Checks that do not apply to a model show "Not measured".
- **Profiles**: windows no longer keep choices on their own. A window opens with the profile you last saved or loaded. The Profile menu has "Update profile", and MTA asks before closing a window with unsaved changes. Room Fill, Fillet all and Cut wire all now have profiles.
- **Windows that stay open next to Revit**: Get Elements, Model Warnings, Model Health, Smart Filter, View Manager, Align Views, Place hangers and Update hangers.
- **Update notice**: the About button turns into "Update" with an amber dot when a new version is out.
- **Easier layouts**: Place hangers, Update hangers and Align Views read from top to bottom in the order you work. Name builders have move-to-top and move-to-bottom buttons and one separator for all blocks. Windows that lock Revit have no minimise button.
- **Faster and safer**: "Select and zoom" in Model Warnings and the views and sheets clean-up no longer get stuck on big models. Closing the highlight bar clears the highlight. Friendlier messages when no model is open, the model is read-only, the view cannot be used for picking, or another user has an element or workset. Typed numbers are kept in safe ranges.
- Cut Wire buttons renamed "Cut two lines" and "Cut between two points". Export Sheets search looks only at sheet name, number and sheet set.


## 1.1.2 (13 December 2026)

- **Hangers:** in a workshared model the workset for new hangers is now picked from a list (Place and Update hangers), not typed. The hanger spacing options are clearer, each with its own numbered picture.
- **Excel Link:** a new Filter step after the categories, with the same rules and sets as Smart Filter, so you can limit the elements before choosing parameters. The export footer keeps its normal button size.
- **Export Sheets:** fixed the error "revision numbering is per sheet".
- **Get Elements:** no longer stops with an error when a sheet is open; it asks you to open a view instead.
- **View Manager:** the actions are now separate cards, all visible.
- **Model tools (beta):** new icons for the Model menu and its buttons, a friendlier Model Health summary, and tables that fit small windows.
- New icon for the Fixtures menu.
- Many layouts checked at small and large window sizes: long texts wrap and tables no longer hide columns.


## 1.1.1 (12 December 2026)

- New **Model** menu in the MTA panel (beta, not fully tested yet): **Model Health** (a read-only report card of the model with limits you can change), **Model Warnings** (duplicate Mark fixes, Revit warnings, electrical checks, duplicates and tiny pieces) and **Model Cleaner** (unused styles and types, views and sheets, CAD and links, families and groups, rooms and spaces, electrical clean-up, and Wipe for handover on a separate copy). Every fix has a preview and is one undo step.
- **Cable-tray hangers:** Place, Update and Delete hangers, with layouts side by side, clash avoidance and rod sizes.
- **Profiles:** one shared Profile menu in every tool window to save, import and reset your choices.
- Export Sheets: DWF and DWFX export fixed; DGN removed from the report.
- Smart Filter profiles, Excel Link rules and many per-run options moved from Settings into the tool windows.
- Safer in Revit: protection against crashes from fast clicks and unusual input.
- Free 3-month trial on one device; after sign-in a licence works on up to 3 devices.


## 1.0.1 (10 December 2026)

- **Free 3-month trial:** new users sign in with their email and get 3 months free on 1 PC. The sign-in window says so, MTA welcomes them with the trial end date, and the License window shows a **Free trial** badge with the days left.
- When a free trial ends, MTA says so clearly and shows who to contact to keep using it.


## 1.0.0 (10 December 2026)

First public version, for Revit 2024, 2025, 2026 and 2027.

- **Circuits:** Arrange Circuits, Circuit Design (cable and breaker sizing with derating and voltage drop), Circuit Contents, Transfer Circuits.
- **Fixtures:** Room Fill, Renumber, Get Elements.
- **Drafting:** Fillet (one by one or all in the view) and Cut Wire (at a crossing, between two points, or all wires in the view).
- **Cable catalogues:** Alfanar and Riyadh Cables (Saudi Arabia, 60 Hz), Elsewedy (Egypt, 50 Hz).
- **Progress window** with a safe Cancel for long jobs: cancelling undoes everything that run changed.
- **Settings, License and About**, including the update check.
- Per-user setup: no administrator rights needed.

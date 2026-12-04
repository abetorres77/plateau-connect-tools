# PEI Tracker

Trimble Connect 3D Viewer tool (build v2026.12.04d; first build was called "Color & Dates"). Sixth tool of the Plateau Tools extension, menu item **Tracker**.
Modelled on Construsoft's "Color Models Extension for Trimble Connect" (https://marketplace.trimble.com/en/product/650979), plus installation dates saved in the Connect project.

## Files in this folder

| File | Purpose | Published |
|---|---|---|
| `install.html` | the tool (single page) | yes |
| `manifest-install.json` | stand-alone install manifest (3D Viewer panel) | yes |
| `README-install.md` | this file | yes |
| `deploy.ps1` | publishes the three files above to GitHub Pages (`abetorres77/plateau-connect-tools`) | no |
| `harness-install.html` | offline test host (fake viewer + fake Connect services) | no |
| `trimbleconnect.workspace.api.js`, `icon.png` | copies so the harness runs from this folder; the published copies come from the Trimble Connect folder | no |

The menu entry lives in `Y:\Private\abe.torres\Claude Drive\Trimble Connect\index.html` (launcher button, project menu item `install`, "Open the 3D Viewer" card). Publishing the tool therefore takes two deploys: this folder's `deploy.ps1` and the Trimble Connect folder's `deploy.ps1`.

## Installation date tab

One window: selected count, date, color, **Save**; **Export to Excel**; **Delete saved dates**; the list of saved dates. Status / note, the other coloring modes, Reload and CSV are under *More options*. The model is painted from the saved colors whenever the dates are read.

**Delete saved dates** (project admins only; the button and the checkboxes are hidden for everyone else): tick the checkboxes in the saved-dates list (the header box ticks every date shown) and it deletes those; with nothing ticked but objects selected in the model it deletes their dates; with nothing selected it asks for a second click and then deletes every saved date in the project.

**Restore deleted** (project admins only): lists the dates that were deleted (date, object, model, day deleted), all ticked; **Restore checked** writes them back. Deleted sets stay in the property set service as tombstones (`.../psets?deleted=true`); values come from the tombstone, or for older ones from `/psets/{link}/{lib}/{def}/versions?deleted=true`.

**Find**: the box above the saved-dates list filters it (object, model, date, status, note, object id). Clicking a row, pressing Enter in the box or **Select in model** selects and zooms to those objects (the element and the geometry under it).

1. Select objects in the viewer.
2. Pick the date and the color (Installed or Planned, optional note). The last color used is remembered per status.
3. **Save date and color**: one click stores both and paints the objects. **Clear date on selection** removes it. **Reload from Connect** reads the saved dates again.

Where the date goes: Trimble Connect's Property Set service.

- One library per project: id `pei-install-<projectId>`, name "PEI Install Tracking".
- One definition `installation` ("PEI Installation"): Installation Date, Status, Color, Note, Object, Model, Object ID. A library made by the first build gets the Color property added on the next save.
- One property set per object, linked as `frn:entity:<permanent object id>`.
- The first save creates the library, sets a policy that lets every project member read and write, and registers the library with the project (Organizer tree `ProjectContext`, node `PSetLibs`) so Connect's own Properties panel can list it. **A project admin has to do that first save.**
- Revit exports: the viewer selects the `Solid` leaves; the tool walks up to the element (`Element · Category`) and stores the date there.

**Color model** paints by Saved color (default: each object in the color saved with its date), Installed / planned, month or week. In the last three, dates after the *As of* day count as planned. *Grey out objects without a date* dims everything else and is on by default. Tracker's colors are only there while Tracker is open: closing the tool (the x, the Tools menu, or picking another panel in the viewer) puts the whole model back in its original colors; the dates stay saved and are painted again the next time Tracker opens. The legend rows and the table rows select the objects; **Export to Excel** downloads an .xlsx: sheet *Installed* (status Installed, dated today or earlier) and, when there are any, sheet *Planned*; date, status, color (cell filled with it), object, model, note, object id. The workbook is written by the page itself (no library). **CSV** exports the table as shown.

Colors are painted from the saved dates each time. They are not stored in the model.

## Test offline

```
cd "Y:\Private\abe.torres\Claude Drive\Color by property"
python -m http.server 8791
```

Open `http://127.0.0.1:8791/harness-install.html?auto=1`. The harness runs the whole script and logs it (fake viewer with a Revit-style model and a flat Civil 3D model, in-memory fake property-set / organizer services). `&member=1` = the user is not a project admin: the library already exists and deleting is refused.

## Admin-only delete

The role is read with the access token: `GET {tc-api}/users/me`, then `GET {tc-api}/projects/{id}/users` and the entry's `role` (`ADMIN`). If either call fails the user counts as not an admin and the reason is shown under the buttons. The property set service has no separate delete permission (a delete is a write with `deleted: true`), so this rule lives in the tool, not on the server.

## Not yet verified in real Connect

- That `projects/{id}/users` answers for a non-admin member and that the role field reads `ADMIN`.

- That the extension's access token is accepted by pset-api / org-api.
- The id format `convertToObjectIds` returns (the tool compresses 36-character GUIDs to the 22-character IFC form for .ifc models only).
- That the set shows in Connect's native Properties panel.
- That `setObjectState` with `recursive: true` colors the geometry under a Revit element (the date coloring also passes the child ids explicitly).
- Licence: Connect's own UI needs Business Premium to apply property sets.
- Dates follow the object's permanent id; a new model version that changes ids loses them.

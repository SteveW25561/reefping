# 3D prints

All enclosures here have been **printed and fit-checked** with the boards, CO₂ sensor and buzzer fitted (4.3-inch and 7-inch builds).

Print settings: **PETG, 0.2 mm layers, 3 perimeters, supports off**, in the orientation placed in the file. `.3mf` files carry orientation and the colour logo; `.stl` files are plain single-colour.

Each folder has an `editable/` subfolder with the source CAD, if you want to change a design:
- `.step`: opens in any CAD program (Fusion, FreeCAD, Onshape...)
- `.sc`: SolidCraft source
- `.scad`: OpenSCAD source

| Folder | Printable files |
|---|---|
| [`4-inch/`](4-inch) | Case back (keyhole wall mount) and ribbon desk stand for the Waveshare 4-inch board |
| [`4.3-inch/`](4.3-inch) | Case A or B, matching front frame, CO₂ lid |
| [`7-inch/`](7-inch) | Case (plain or logo), optional buzzer strap |

## 4-inch

- `4in_back_*` replaces the factory back plate. Wall screws: #6 pan head, 54 mm apart.
- `4in_stand-ribbon_*`: desk stand, with a plain, raised-badge, engraved-badge or colour-logo version.

## 4.3-inch

- Case **A**: uses the board's built-in USB-C port on the upper right side; no extra cable. Case **B**: an internal right-angle USB-C flat cable to a panel-mount USB-C socket on the underside, to hide the cable (cable is listed in the [BOM](../bom/BOM.md)).
- Print the matching front frame (`front-frame-A` / `-B`, in black) and the `co2-lid`.
- Optional 4 × M2.5 screws secure the board.

## 7-inch

- Hot-glue the buzzer module into its holder in the case. The optional strap is less reliable than glue.

## Licence

Personal, non-commercial use only. You are welcome to print, modify and remix these files and share your remixes free of charge, with credit to ReefPing / Steve Wong and under the same non-commercial terms. Remove the ReefPing logo from anything you share: the logo may only be used on a ReefPing device you build for yourself. See [LICENSE](../LICENSE).

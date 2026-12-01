# Mast and inserts

Bolt-on antenna support used by the Field Roost, the Laptop Perch and the Phone Nest. The mast sits on the column's guard cup, and a TPU insert grips the antenna so the radio's SMA jack only carries a short jumper.

## Recommended mast — v4.4 Option B (print-proven)

**Print** [`rtlsdr_v4_4_mast_open_front.stl`](rtlsdr_v4_4_mast_open_front.stl). This is a drop-in replacement for the original v4.1 enclosed mast. The cage is 40 mm taller and the +x face is an open C-shroud, so a common 15 cm (6 in) jumper fits with a comfortable loop. Do not reprint the stand, the M4 bolts or the TPU inserts — they still fit.

![v4.4 Option B open-front mast](preview_v4_4_iso.png)
![v4.4 Option B print orientation, skirt on the bed](preview_v4_4_print.png)

**Print-proven 2026-12-01** in PLA. It works with a 6 in (15 cm) RG316 SMA female-bulkhead to SMA male jumper. Straight SMA ends are fine as long as the jumper is at least 6 in. Right-angle ends also work.

### Jumper

**RG316, SMA female bulkhead to SMA male, at least 6 in / 15 cm, straight or right-angle.**

A BINGFU 6 in RG316 SMA F bulkhead to SMA M pigtail is a known-good example: the bulkhead end goes in the deck, and the male end goes on the radio. A 15–20 cm SMA-male to SMA-male jumper (straight or one right-angle end) plus a separate SMA female–female bulkhead also works. Shorter than 6 in is not recommended.

Put the male end on the radio (a right-angle plug, if you have one, should point out the open front) and the bulkhead or straight end up into the deck from below. Screw both ends on in the open and leave the slack in a loop in the bay (bend radius 15 mm or more). The 8 mm nut driver still reaches the bulkhead nut from below.

### Print settings

- **Material:** PETG preferred (PLA is fine indoors; use PETG or ASA if the mast will sit in sun or heat)
- **Orientation:** as exported, skirt flat on the bed, collar up. No supports (overhangs ≤ 45°)
- **Layers:** 0.2 mm, 4 walls, 30 % gyroid, 5 mm brim
- **Size:** 61 × 39 mm footprint, 136.5 mm tall
- **Volume:** 54.71 cm³ (the v4.1 mast was 36.18 cm³)
- **Weight:** about 59 g PETG at the 0.85 effective fill used for the older mast mass model, or about 45 g at 0.65 fill. Solid PETG would be about 69 g.

Reuse one insert: `antenna_insert_na771.stl`, `antenna_insert_rh789_bnc.stl`, or `antenna_insert_srh789_sma.stl`. Other hardware: two M4 × 30 bolts with nyloc nuts, and two zip ties. If you use a male-to-male jumper instead of a bulkhead pigtail, you still need the SMA female–female bulkhead. See the [parts list](../../docs/bom.md) and [assembly](../../docs/assembly.md).

OpenSCAD: `rtlsdr_v4_4_mast_open_front.scad` (`part = "mast"`). Mesh and interface checks are in `gates_v4_4.txt` (`check_connectivity.py --expect 1` passed: one watertight shell, no non-manifold edges).

**Do not print the stand from this file.** That stand is the older, shorter column. Print the [Field Roost](../field-roost/) instead.

## Original v4.1 enclosed mast

The original enclosed mast, [`antenna_mast.stl`](antenna_mast.stl), is still here if you already printed it or you have a short dual-right-angle jumper. It is 40 mm shorter and tighter on jumper routing. Print it upright, skirt on the bed, no supports, 5 mm brim recommended.

OpenSCAD for the v4.1 mast and the inserts: `rtlsdr_v4_1_rugged_antenna_mast.scad`. Set `part = "mast"` or `part = "insert"`, and `ins` to `na771`, `rh789_bnc`, `srh789_sma` or `custom`. Do not print the stand from that file either.

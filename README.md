# Atari 2600 cart shell for 70 mm boards

A 3D-printed Atari 2600 cartridge shell for circuit boards 70 mm wide: wider than a
stock cart board, with the stock finger end. It closes with two hooks and two screws, has
a border on the front that frames a standard label, and prints with no supports.

![The shell](images/shell.png)

## Files

| File | What |
|---|---|
| `stl/label_half.stl` | the label half (the front), with the label border |
| `stl/back_half.stl` | the back half: two hooks at the opening end, two screw holes at the top end |
| `stl/crossbar.stl` | the crossbar, which stands across the opening end with the board's fingers through its slot |
| `bambu/70mm-shell-1-cart.3mf` | Bambu Studio project: one label half and one back half (1 h 47 min, 49 g of PETG) |
| `bambu/70mm-shell-3-carts.3mf` | three of each (5 h 5 min, 148 g) |
| `bambu/crossbars-3.3mf` | three crossbars (38 min, 9 g) |
| `bambu/crossbars-42.3mf` | 42 crossbars (5 h 39 min, 124 g) |
| `board/board-outline-70mm.dxf` | the board's outline in mm, for your PCB tool |

Each cart takes one label half, one back half and one crossbar.

## The board it holds

![The 70 mm board outline](images/board-outline.png)

- 70.0 x 77.0 mm, 1.6 mm thick.
- The finger end is a stock cart board's: the stock tab and chamfers, and a neck 41.275 mm
  (1.625 in) wide up to 29.5 mm above the finger edge. The body above it is 70 mm wide.
- A notch in each long side, 34.925 to 38.913 mm above the finger edge and 1.88 mm deep,
  as high as a stock board's. Tabs in the label half drop into them and hold the board.
- The two top corners are cut at 45 degrees, 2 mm.
- `board/board-outline-70mm.dxf` has the outline with the finger edge on y = 0 and the
  body from x = 0 to 70. Import it as the board's edge (in KiCad: File > Import >
  Graphics, onto Edge.Cuts).

Room for parts, with the shell closed:

- **Label side** (the side with the fingers for D3-D7, A8-A12, +5V and GND; it faces the
  label half): 9.1 mm.
- **Back side:** 5.6 mm. Trim through-hole leads below that.
- Keep clear the bottom 18 mm (the fingers, and the crossbar up to 15.3 mm above the
  finger edge) and the outer 3 mm of each long side of the body (the ribs the board rests
  on, and the ribs that press on it from behind).

## Printing

- Print each part as it lies in its file: the halves outside face down, the crossbar flat
  with its arms up. No supports.
- The long edges of each half's face are rounded. Where the round meets the plate, a 45
  degree slope fills under it (1.76 mm in from the side at the plate, up to 0.88 mm high),
  so the edge's first layers step out evenly, with nothing printed over air.
- We print PETG on a Bambu Lab P2S with a 0.4 mm nozzle and a SuperTack plate. The
  projects in `bambu/` carry those settings: open them in Bambu Studio (File > Open
  Project). On another printer, slice the STLs with these:
  - 0.20 mm layers, 3 walls, Arachne walls
  - elephant foot compensation 0.2 mm (the halves' faces lie on the plate)
  - only one wall on the first layer, infill/wall overlap 35%
  - the first layer at 25 mm/s, its infill at 50 mm/s
  - a generic PETG profile for a cool plate
- The crossbar's arms flex every time the cart goes in, so print it strong: 100% infill,
  the nozzle at 255 C and the part fan held at 20%. The crossbar projects have these; the
  shell projects don't.

## Putting it together

1. Slide the crossbar onto the board's fingers.
2. Lay the board and the crossbar in the label half, the board's label side down: its two
   notches over the two tabs, the crossbar in its groove at the opening end.
3. Set the back half on about 1.5 mm toward the top end, press it down flat, and slide it
   toward the opening until its two hooks catch.
4. Drive two #4 x 5/8 in. flat-head sheet-metal (self-tapping) screws into the holes at
   the top corners.

**Labels:** the standard front label (2.75 x 3.375 in) goes inside the border, with about
0.3 mm to spare on every side. The top end has a recess 71.5 x 14.7 mm, 0.9 mm deep, for
the standard end label (2.75 x 0.5625 in).

## Status

Printed and tested: the first cart, in PETG on a Bambu Lab P2S, fits its board. Print one
cart and try it with your own board in a console before you print a batch.

The 45 degree slope under the face's long edges came after that first cart (December
2026), once a test print showed it smooths those edges; the photos below show the cart
before it.

<p>
<img src="images/printed-front.jpg" alt="The printed shell's front, with the border that frames the label" width="49%">
<img src="images/printed-open.jpg" alt="The printed shell open, with a board on the 70 mm outline in it" width="49%">
</p>

Left: the front, with the border that frames the label. Right: open, with a board on the
70 mm outline in it.

## Credit

Based on "Atari 2600 Cartridge Shell - Easy Print" by norm8332,
https://www.thingiverse.com/thing:1790785, licensed under Creative Commons Attribution
(CC BY). Changed: the inside made 70 mm wide for these boards; a border on the label
half's face that frames the front label; a 45 degree slope under the rounded long edges
of each half's face; fillets where the crossbar's arms meet its plate; two hooks and two
screws in place of the four screws.

## License

Copyright (C) 2026 Newbroo Games, LLC (newbroo.com).

The shell (the STL, 3MF, DXF and image files, and this README) is licensed under the
Creative Commons Attribution-ShareAlike 4.0 International License
(https://creativecommons.org/licenses/by-sa/4.0/). See `LICENSE-CC-BY-SA-4.0.txt`. It is
an adaptation of norm8332's work, licensed under CC BY (see "Credit").

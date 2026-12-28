# CLAUDE.md

Guidance for Claude Code in this repository. `README.md` lists what is here.

- Follow `docs/drawing-style.md`. ЕСКД is deliberate: do not normalise
  designators, symbols or the title block to IEEE or KiCad defaults.
- Current stage: board layout, asked for by the owner on 2026-12-28. The schematic is
  finished: do not change it for the layout without asking.
- Read `docs/protos-r1.md` before proposing pins, supplies or parts. It keeps
  owner's decisions, facts read from documents, and proposals apart; keep them
  apart when editing, and replace superseded statements.
- Parts: most should be stocked by LCSC or JLCPCB (owner's rule). Check the stock
  before proposing one. Genuine and good quality comes before saving cents, in
  balance with the price; see "Parts" in `docs/protos-r1.md`.
- The lines on page 1 are graphics, not nets. Real connections are drawn on
  the pages.
- KiCad may have a file open: check for `*.lck` before editing one.
- After any change to a schematic or the library, run ERC (`README.md`) and
  look at the exported PDF.
- `docs/sg2002-pins.md` and the `SG2002` symbol state the same pins; change both.

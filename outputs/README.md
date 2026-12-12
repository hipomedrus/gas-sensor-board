# KiCad exports

Run these commands from the repository root with KiCad 10. Git ignores the generated files in this directory.

## Schematic and netlist

```bash
mkdir -p outputs/review
kicad-cli sch export pdf -o outputs/review/GasAnalyzer-schematic.pdf hardware/GasAnalyzer.kicad_sch
kicad-cli sch export netlist -o outputs/review/GasAnalyzer.net hardware/GasAnalyzer.kicad_sch
```

## Gerbers and drill files

Before generating files for fabrication, refill the copper zones in KiCad, run DRC, and save the board. Start with an empty output directory and review the plotted Gerbers and drill files against your fabricator's requirements.

```bash
mkdir -p outputs/manufacturing
kicad-cli pcb export gerbers \
  --layers F.Cu,B.Cu,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts \
  --no-protel-ext -o outputs/manufacturing/ hardware/GasAnalyzer.kicad_pcb
kicad-cli pcb export drill \
  --format excellon --drill-origin absolute --excellon-units mm \
  --excellon-separate-th -o outputs/manufacturing/ hardware/GasAnalyzer.kicad_pcb
```

For a stencil order, export the paste layers required by your fabricator.

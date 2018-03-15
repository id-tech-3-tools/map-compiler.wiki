# VIS Switches

## Fast

Usage: `-fast`

Calculates only very rough VIS data, not really useful for VIS purposes.

## Hint

Usage `-hint`

Merges BSP leaves except for hint portals before calculating visibility list. Faster, decent VIS calculation.

## Merge

Usage: `-merge`

Merges BSP leaves before calculating visibility list. Faster, decent VIS calculation.

## Mergeportals

Usage: `-mergeportals`

Only merges VIS portals on the same plane, but doesn't merge clusters. Less crude than `-merge`, doesn't usually hurt FPS.

## Nopassage

Usage: `-nopassage`

Only use `PortalFlow` VIS, usually hurts FPS.

## Nosort

Usage: `-nosort`

Disables portal sorting by complexity before calculating VIS. Usually slower.

## Passageonly

Usage: `-passageOnly`

Only use `PassageFlow` VIS, usually hurts FPS.

## Prtfile

Usage: `-prtfile <path/to/file.prt>`

Selects `.prt` `file to read.

## Saveprt

Usage: `-saveprt`

Saves portal file after VIS calculation is done.

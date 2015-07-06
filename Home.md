Name extruded positions from MicroManager PositionList.pos JSON files:

`jq -r '.POSITIONS | [.[].LABEL] as $labels | keys | .[] | "mv \(.).tif \($labels[.]).tif"' < ../../m0m1-PositionList.pos | sh`

Convert multi-page TIFFs into ZOT JPEGs:

`ls *.tif | parallel --bar convert {} {.}_%03d.jpg`
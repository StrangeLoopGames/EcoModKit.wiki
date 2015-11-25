# Modding Tutorial: Indicators

## Overview

Indicators are effects used in Eco to show a specific player in-world feedback.  Things like the boxes around construction sites and enclosure feedback while building are examples of indicators.

Usually, indicators are per-player, in-world, and do not affect anything in the world.  They merely show something about the area in which they are placed.

All indicators must be controlled from the server, so these are all server commands.

## Indicator: Path

`IndicatorDrawer.Obj.DrawPath(Player player, List<Vector3i> positions)`  

Draws a path through the positions supplied on player's screen.

## Indicator: Bounding Box

        IndicatorDrawer.Obj.SetSquareStart(Player player, Vector3i corner1)

        IndicatorDrawer.Obj.UpdateSquareCorner(Player player, Vector3i corner2)

        IndicatorDrawer.Obj.ConcludeSquare(Player player)

Draws a large, opaque cube around the area encompassed by corner1...corner2.  This indication is split into three parts in order to allow gradual placement of the cube, as seen when creating construction sites.

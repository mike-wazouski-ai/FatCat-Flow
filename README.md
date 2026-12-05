# FatCat Flow

**Author:** FatCat  
**Project:** https://github.com/mike-wazouski-ai  
**Blender version:** 3.5.1 or newer (declared minimum)  
**License:** GNU GPL-3.0

FatCat Flow provides mesh-editing tools for smoothing, straightening, and shaping edge loops, plus a tool for placing selected vertices along a curve.

## Installation

1. Download the repository and extract it.
2. Install the `fatcat_flow` add-on folder from **Edit > Preferences > Add-ons > Install from Disk...**, or copy the folder into Blender's `scripts/addons` directory.
3. Enable **FatCat Flow** in Blender Preferences.

## Where to find the tools

Enter **Edit Mode** on a mesh. The edge tools are added to the **Mesh > Edges** menu and the right-click context menu. The vertex tool is added to the vertex menus and context menu. You can also find the operators with Blender's **F3** search. FatCat Flow does not register default keyboard shortcuts.

## Tools

### Set Flow

Adjusts selected edge loops to follow the surrounding surface curvature. The operator panel provides:

- **Mix:** blend between the starting shape and the adjusted result.
- **Tension** and **Iterations:** control curve tightness and repeated smoothing.
- **Min Angle:** ignore curvature past the specified angle.
- **Blend Mode:** blend by vertex count or by a fraction of the loop.
- **Blend Start/End** and **Blend Curve:** control how the adjustment fades near the loop ends.

### Set Curve

Shapes an edge loop along a curve. Adjust **Mix** and **Tension**; enable **Use Rail** to keep the first and last edges in place.

### Set Linear

Places the selected edge loop on a straight line between its endpoints. **Space Evenly** distributes vertices at even distances; with it disabled, the original spacing is projected onto the line.

### Set Vertex Curve

Select a sequence of vertices in order, then run the tool. FatCat Flow finds paths between the selected points and curves the path. Two points create a half-circle; three points define a circular path; four or more points define a spline. The operator offers controls such as tension, evenly spaced points, topology-distance path search, and half-circle direction.

## Workflow tips

1. Select the mesh and enter Edit Mode.
2. Select the edge loop or ordered vertices to edit.
3. Run the corresponding FatCat Flow operator.
4. Adjust the operation in Blender's last-operation panel (**F9**) if needed. The operations support Blender undo.

For Set Flow and Set Curve, **Alt** can reuse the last operator settings. If no geometry changes, check that the correct mesh elements are selected and that the object is in Edit Mode.

## License

FatCat Flow is distributed under the GNU General Public License, version 3. See `LICENSE`.

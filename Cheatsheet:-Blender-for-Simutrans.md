### Object mode

#### Edit parameters of newly-created mesh object

```F6```

NB: This must be done *immediately* that the mesh is created

### pak128.Britain(-Ex)

#### pak128.Britain scale magic number

```3.610107868819751```

### Tile measurements

At the magic scale, the east edge of the rendered tile is 15m on the X axis. Note that this is slightly (one in-game pixel?) beyond the Pavement object's edge.

But note that the Pavement (and therefore the rendered tile) are **not** centered on Blender's 0,0 axis in any existing .blend file I have seen, which is a really unfortunate mistake that was presumably made at the creation of the pakset. Therefore all measurements must be calculated relatively (though using Blender's global co-ordinate system, not local co-ordinates.

Therefore, to move objects between the left and right tiles (on the in-game X-axis), you must select all objects that will be rendered and move them 30m. Unfortunately, the Move `g` command does not work in metres, even if you have switched to meters, so you must use `g`+`x`+(`-`)`8.310001` (i.e. 30/3.610107868819751). I suspect that this may introduce minor rounding errors over time, but it shouldn't be a huge problem at 128x128px scale.

If your building is too high for a single Simutrans tile (the top of the building is missing), then you must select the whole building and move it down 50m on the Z axis by selecting `g`+`z`+`-13.8500016667`. Then return it to its previous position.

~~using Blender's 3DView > Properties (only opens with shortcut `n`) > Transform > Location > X (this is the Properties toolbar on the right of 3D View, not the Properties Editor that opens in a separate internal window). You must type (`-`)`15m`, not just `15`.~~

5m = `1.38500016667`

~~8.5m = 2.35450028333~~

15m = `4.1550005`

30m = `8.310001`

### General FAQs

#### Why do my objects have inconsistent scales/measurements?

Because Blender does not automatically recalculate the Edit Mode measurements when you change the scale in Object Mode.
Explanation [here](https://blender.stackexchange.com/questions/234948/edges-of-clearly-different-size-display-same-edge-length). "To fix it, select the object in Object Mode and press `Ctrl+A` (apply) and select scale."
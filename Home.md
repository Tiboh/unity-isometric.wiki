# Isometric tilemap with elevation, slope and shadows

Hello,
I just wanted to share my experience as a beginner in Unity and the way I’m using isometric Tilemap with my requirements. Here is the summary of my attempts and struggles. 

Prior to this I read in some forum, developing an isometric game as a beginner is difficult, and is even a trap. It could be easier to do it in 3D directly. [https://forum.unity.com/threads/beginner-question-isometric-tilemaps-necessary-recommended-why.1424550/#post-8951691](https://forum.unity.com/threads/beginner-question-isometric-tilemaps-necessary-recommended-why.1424550/#post-8951691)

So I hope it will help other beginners that are trying to make a 2.5D game. I'm also really interested in feedback from more advanced users of Unity. I’m sure my solution could be greatly improved, please share your knowledge if I can improve it.

My main inspiration is Final Fantasy Tactics, and particularly the “Advance” subseries.

![Untitled](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/Untitled.webp)

Based on this inspiration, my objectives are

- an isometric map
- elevation : some tiles on top of others to make mountains or ditches
- not only cubic tiles : slopes
- tile/tilemap shadows
- being able to choose a tile with the mouse or the keyboard

# 1st attempt : using only one Tilemap with tiles

The basic way to use Tilemap. See documentation [https://docs.unity3d.com/Manual/Tilemap-Isometric-CreateIso.html](https://docs.unity3d.com/Manual/Tilemap-Isometric-CreateIso.html)

- Unity 2022 LTS (2022.3)
- Project type : 2D Core project (Unity's built-in renderer)
- Hierarchy
    - Camera (Projection = Orthographic)
    - Grid (Cell Layout = Isometric Z as Y)
        - Tilemap (Mode = Individual)
    - Light 2D (to generate shadows)

**Summary**

- Easy to set up to experiment
- But didn’t find a way to use the mouse to correctly choosing a tile with elevation (z > 0)
    - the tile position returned was always the ground tile (z = 0) even on elevated tiles
    - if I wanted to find the highest tile from this ground tile, I just had to look in my tile list and return the corresponding highest tile (e.g., ground tile = (4,5,0) → if highest z = 2 for this tile, return (4,5,2) ). But this method doesn’t work, because of the isometric offset on z : higher tiles are displayed higher on the screen. The higher the tile to be selected (z), the greater the offset. So even if the mouse is on the highest tile, the selected tile position will be wrong. I could have calculated the offset, but it was for me too complicated to understand how.

```csharp
Vector3 mousePosition = Camera.main.ScreenToWorldPoint(Input.mousePosition);
Vector3Int tileGroundPosition = tilemap.WorldToCell(mousePosition);
Vector3Int selectedTilePosition = HighestTileFrom(tileGroundPosition); // Wrong. Offset when z > 0
```

- Slopes were not selectable at the bottom of the slope with the mouse either : their physical shape by using Tilemap tiles is cubic like other tiles, instead of having the slope shape (see 3rd attempt for the resolution)
- But no Tile shadow due to built-in renderer Unity project type : universal render pipeline is necessary (see 2nd attempt for the resolution)

![one tilemap - mouse offset on elevations.gif](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/one_tilemap_-_mouse_offset_on_elevations.gif)

# 2nd attempt : several Tilemap with tiles on URP

After my first attempt, I needed to find another solution to fix at least two major problems

- shadows on tilemap
- being able to select tiles with mouse
- (handling slope also, but with the other problems, I was ready to give up this objective if needed)

I saw there is a way to display shadows for Tilemap by using the universal render pipeline, instead of the Unity’s built-in : [https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/manual/2DShadows.html](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/manual/2DShadows.html). You can simulate shadow with a 2D Light, for each game object (Tilemap in my case) with a Shadow Caster 2D.

For the tile selector with mouse, as we saw there is an offset for z > 0 tilemaps in my 1st try, it would mean, I needed to use several Tilemap instead of one, to avoid having the offset.

- Project type : Universal 2D Core (URP) (the documentation to migrate from a built-in render pipeline [https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/InstallURPIntoAProject.html](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/InstallURPIntoAProject.html))
- Hierarchy
    - Camera (Projection = Orthographic)
    - Grid (Cell Layout = Isometric Z as Y), and as many Tilemap as need for each layer of elevation
        - …
        - Tilemap 2
        - Tilemap 1
        - Tilemap 0
    - Global Light 2D (necessary to avoid having all sprites black)
    - Light 2D (to generate shadows)

![several tilemaps - shadows.gif](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/several_tilemaps_-_shadows.gif)

**Summary**

- By adding a Shadow Caster 2D for each Tilemap, I have shadows ! It was not perfect, but it works well for many cases. But it requires shaping the shadow manually (”Edit shape” in the Shadow Caster 2D component) for each Tilemap. Too tedious.

![several tilemaps - shadows shaping.gif](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/several_tilemaps_-_shadows_shaping.gif)

- I updated my code to handle several tilemaps : I loop on every tilemap from the higher one, to the lower one. I return the tile found on the tilemap I’m checking, on my mouse position with a zOffset to simulate my mouse hovering each tilemaps.

```csharp
for (int i = _tilemaps.Count-1; i >= 0; i--)
{
    Tilemap tilemap = _tilemaps[i];
    Vector3Int zOffset = new Vector3Int(0, 0, i-1);
    Vector3Int selectedTilePosition = tilemap.WorldToCell(mousePosition + zOffset);
    if (tilemap.HasTile(expectedTilePos))
    {
        newCell = expectedTilePos;
        newTilemap = tilemap;
        break;
    }
}
```

![several tilemaps - slope outline.gif](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/several_tilemaps_-_slope_outline.gif)

- I still had a problem for selecting slopes : `WorldToCell` considers the tile as cubic, and is not aware of the custom shape of a slope. I tried some variants by using Tilemap Collider 2D on each Tilemap, adding a custom physic shape for slope tiles, playing with the sprite pivot center, and using `ClosestPoint` , but I was not able to make it work.

```csharp
// Does not work
Collider2D[] hitColliders = Physics2D.OverlapPointAll(mousePosition);
...
for (int i = hitColliders.Count - 1; i >= 0; i--)
{
   ...
   Vector3 hitPoint = hitColliders[i].ClosestPoint(mousePosition);
   Vector3Int cellPos = tilemap.WorldToCell(hitPoint + zOffset);
   ...
}
```

# 3rd and last attempt : use GameObject as tiles

My 2nd attempt, showed me that shaping shadow casters was too tedious, and selecting slope with a mouse was still a problem.

To fix my slope detection, I use the same hierarchy and components, but this time instead of using basic Tile in Tilemap, I use GameObject as Tiles, with a new component `CustomTile`. And to correctly collide with a slope, I attach Polygon Collider 2D component to each tile prefab. This Collider 2D will take into account my custom shape from the Sprite Editor.

![Untitled](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/Untitled.png)

Now I can paint my tile prefabs with the GameObject brush from the Tile Palette, instead of using the default brush. To detect the collision between my mouse and each tile, I can use `Physics2D.OverlapPointAll`

```csharp
Vector2 mousePosition2D = Camera.main.ScreenToWorldPoint(Input.mousePosition);
List<Collider2D> hitColliders = Physics2D.OverlapPointAll(mousePosition2D).Reverse().ToList(); // From top to bottom
if (hitColliders.Count > 0)
{
    CustomTile newSelectedTile = hitColliders[0].GetComponent<CustomTile>(); // Only the highest tile, others are hidden
    if (newSelectedTile != null && newSelectedTile != SelectedCustomTile)
    {
        SelectedCustomTile = newSelectedTile;
    }
}
```

![game object - slope are ok.gif](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/game_object_-_slope_are_ok.gif)

But with this method, we can’t use `WorldToCell` anymore to get my integer tiles position, as tilemaps are only used to lay out my custom tiles, and are not aware of the cartesian position of our custom tiles. The only information I have is the GameObject transform position in my scene. It’s a problem if I want to set the player on a specific tile easily, or to make operations with decimal numbers with an isometric distribution.

![Untitled](Isometric%20tilemap%20with%20elevation,%20slope%20and%20shadow%204a3f12f8f235404c95d6ee21ca1cd9ce/Untitled%201.png)

To transform isometric position to cartesian position, I do a linear transformation based on this matrix, that corresponding to my tile width and height (1 unit x 0.5 unit, or 32x16px sprites)

$$
\mathbf{M} = \begin{pmatrix}
1 & 2 & -0.5 \\
-1 & 2 & -0.5 \\
0 & 0 & 1
\end{pmatrix}

$$

```csharp
public class CustomTile : MonoBehaviour {
    public Vector3Int cartesianPosition;
    ... 
}    

public class MapManager : MonoBehaviour {
	...
  private void AssignTilePositions()
  {
      foreach (CustomTile tile in _tiles)
      {
          Vector3 position = tile.transform.position;

          // {{1,2,-0.5},{-1,2,-0.5},{0,0,1}}
          // CeilToInt to avoid the -0.5 offset on x and y due to the grid
          int cartesianX = (int)Mathf.CeilToInt(1f * position.x + 2f * position.y - 0.5f * position.z);
          int cartesianY = (int)Mathf.CeilToInt(-1f * position.x + 2f * position.y - 0.5f * position.z);
          int cartesianZ = (int)Mathf.CeilToInt(position.z);  // Z remains unchanged

          tile.cartesianPosition = new Vector3Int(cartesianX, cartesianY, cartesianZ);
      }
   }
}
```

For the shadow, we saw it’s useful to distribute tiles on several layers (for each z), but shadow caster shape need to be shaped manually. To do it automatically, I used the ShadowCaster2DExtensions from Alex Villalba [https://forum.unity.com/threads/script-for-generating-shadowcaster2ds-for-tilemaps.906767/](https://forum.unity.com/threads/script-for-generating-shadowcaster2ds-for-tilemaps.906767/). This required to

- set “Used by composite” to true on the Polygon Collider 2D component for each tile
- add a temporary Composite Collider 2D on each Tilemap
- generate the Shadow Caster 2D in the new Unity tools with the extension
- and remove the Composite Collider 2D (+ Rigidbody 2D) from the tilemap, otherwise the mouse collider on each Tilemap will not work anymore

As MelvMay said in the same post, in Unity 2023 there is an official solution to reproduce this solution ([https://forum.unity.com/threads/script-for-generating-shadowcaster2ds-for-tilemaps.906767/page-2#post-8707710](https://forum.unity.com/threads/script-for-generating-shadowcaster2ds-for-tilemaps.906767/page-2#post-8707710)). I was not able to use it because I’m usign the 2022 LTS for the moment.

It means, now I have

- an isometric map ✅
- elevation ✅
- slopes ✅
- tilemap shadows ✅
- mouse/keyboard tile selection ✅

Voilà, I hope it will help a lot of beginners to understand the basics of using Tilemap and Unity, and that I will have the pleasure to play great games inspired by Final Fantasy Tactics Advance in the following years.

# Tips and points of attention

To help the more beginners that struggle with the Unity Editor UI, here is the little things I struggled to that can help

- Great tutorial to begin with and understand the basics [https://blog.unity.com/engine-platform/isometric-2d-environments-with-tilemap](https://blog.unity.com/engine-platform/isometric-2d-environments-with-tilemap)
- Use URP when you create your project instead of the built-in if you want to use Shadow Caster 2D, but look at the limitation of the URP compared to built-in to ensure your project fits
- Concerning isometric tilemap usage
    - set your camera to “Orthographic” and not “Perspective”
    - when creating your grid, set your cell size correctly based on the width and height of your tiles sprites. It’s usually (1, 0.5, 1) meaning the width (1) is twice the size of the height. It’s the case if you have 32x16 pixels tiles like in my examples. Your “Cell Layout” should be “Isometric Z As Y”
    - set your transparency sort axis based on your tile width/height. It’s important if you have several layers. If you are using URP, you can set it in the Renderer 2D Data file (Assets/Settings folder). The value is usually (0,1,-0.26). Set the “Sort Axis” of your Tile Palette to the same values. If you set it correctly, your tile should display correctly, without needed to play with the “Sorting Layer” and “Order in Layer” parameters in your tile Sprite Renderer component. In my case they are both set to “Default” and “0”
    - in your tile palette
        - if you want to use the GameObject Brush, you must install the com.unity.2d.tilemap.extras package in the Unity Package Manager
        - if you want to set higher tiles, you can set the Z position with your keyboard + and - keys
- For sprites
    - when you select your sprite file, in the inspector tab
        - if you are using Aseprite : do not forget to set your import mode to “Sprite Sheet”, it’s by default “Animated Sprite”
        - set the pixels per unit to your tile width (32 in my case) : it will avoid playing in the editor with ridiculous small numbers in the Unity Editor to set game object positions, or text mesh pro font size
    - In the sprite editor
        - do not forget to “Apply” your change if you change something in this editor
        - for my need, I experimented that letting the default pivot point to center (0.5,0.5) is better to avoid playing with the collider offset in tile game objects
        - do not forget you can use the Sprite Editor dropdown to set the custom physics shape to each custom tiles (slope for example). If you change these values, and you don’t see any changes in the collider of the corresponding tile, try to “Reset” the collider by clicking ⋮ first
- If you are using URP for shadows
    - don’t forget to add a global light 2D, otherwise your scene will be black
    - in your light 2D component, enable shadows by checking the “Strength” checkbox and add a value > 0, and in your Shadow Caster 2D components, enable “Casts Shadows”
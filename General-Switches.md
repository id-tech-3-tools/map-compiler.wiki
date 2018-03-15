 # General Switches

 ## Analyze

 Usage: `-analyze [-lumpswap] [-v] <path/to/map.bsp>`

 Analyzes a BSP files and outputs information about it. Use `-lumpswap` when analyzing Call of Duty BSP format. This is a solitary switch and only allows path to a compiled BSP.

 ## Convert

 Usage: `-convert [-format <format>] [-options] [-v] <path/to/map.bsp/map>`

 Converts BSP or map file into the specified format. Available formats are:

 ```
 ase
 map
 map_bp
 obj
 darkplaces
 dq
 ef
 etut
 ja
 jk2
 nexuiz
 prophecy
 qfusion
 quake3
 quakelive
 reaction
 sof2
 tenebrae
 tremulous
 unvanquished
 wolf
 et
 xonotic
 ```

 If `-format` isn't specified, defaults to ASE conversion.

 ### Options

`-ne <N.N>`

Sets normal epsilon to `N.N` for plane snapping.

`-de <N.N>`

Sets distance epsilon to `N.N` for plane snapping.

`-shaderasbitmap, -shadersasbitmap`

Writes shader name into `BITMAP` field of materials in ASE model conversion, allowing shaders to work properly in models.

`-lightmapastexcoord, -lightmapsastexcoord`

Writes lightmaps as model materials for UV mapping. Only works on external lightmaps.

`-deluxemapastexcoord, -deluxemapsastexcoord`

Writes deluxemaps as model materials for UV mapping. Only works on external deluxemaps.

`-outfile <path/to/file>`

Specifes output directory for converted file.

`-readbsp`

Forces BSP file reading for conversions that don't normally allow it.

`-readmap`

Forces MAP file reading for conversions that don't normally allow it.

`-meta`

Creates meta surfaces during coversion.

`-patchmeta`

Creates meta surfaces from patch meshes during conversion.

## Export

Usage: `-export [-v] <path/to/map.bsp`

Exports internal lightmaps from compiled bsp to external `.tga` images. This is a solitary switch and only allows path to a compiled BSP.

## Exportents

Usage: `-exportents [-v] <path/to/map.bsp>`

Exports entities from a compiled BSP to `.ent` file.

## Fixaas

Usage: `-fixaas [-v] <path/to/map.bsp>`

Fixes checksum of existing `.aas` botfile to work on another BSP than it was originally generated from.

## Force

Usage: `-force`

Ignores errors when reading broken/unsupported BSP files, eg. when decompiling.

## FS_Basepath

Usage: `-fs_basepath <path/to/game>`

Defines the path from which q3map2 reads assets from. You can define up to __10__ of these, each definition starting with `-fs_basepath`.

## FS_Forbiddenpath

Usage: `-fs_forbiddenpath <path/to/folder>`

Stops reading of pak files from specified folder. You can define up to __64__ of these, each definition starting with `-fs_forbiddenpath`.

## FS_Game

Usage: `-fs_game <modname>`

Enables support for loading assets from game mod directory in addition to base game directory. `fs_basepath` must be set. You can define up to __10__ of these, each definition starting with `-fs_game`.

## FS_Home

Usage: `-fs_home <path/to/home>`

Sets user home path on Linux.

## FS_Homebase

Usage: `-fs_homebase <path/to/folder>`

Specifies where the user home directory name is on Linux.

## FS_Homepath

Usage: `-fs_homepath <path/to/home>`

Sets users both `fs_home` and `fs_homebase` on Linux.

## FS_Nobasepath

Usage: `fs_nobasepath`

Stops loading base paths in VFS.

## FS_Nohomepath

Usage: `fs_nohomepath`

Stops loading home paths in VFS.

## FS_Pakpath

Usage: `fs_pakpath <path/to/folder>`

Adds folder to read pak files from. You can define up to __200__ of these, each definition starting with `-fs_pakpath`.

## Game

Usage: `-game [gamename]`

Loads pre-defined settings for specified game. Defaults to `quake3`.

## Help

Usage: `-help, -h, --help`

Prints usage information.

## Import

Usage: `-import [-v] <path/to/map.bsp>`

Imports exported lightmaps back into a compiled BSP. Lightmaps must be in a subfolder inside the folder where the BSP is located. Importing lightmaps only works if they were exported from the same unmodified BSP. This is a solitary switch, and only allows path to the compiled BSP.

## Info

Usage: `-info <path/to/map.bsp>`

Displays information of a BSP. This is a solitary switch and only allows path to a compiled BSP.

## Minimap

Usage: `-minimap [options] [-v] <path/to/map.bsp>`

Creates minimap image of a compiled BSP.

### Options

`-size <N>`

Sets generated minimap size to `N`.

`sharpen <N.N>`

Sets sharpening coefficient to `N.N`.

`-samples <N>`

Sets minimap supersampling amount to `N`.

`-random <N>`

Sets minimap random supersampling to `N`.

`-border <N.N>`

Sets amount of black area around the map to `N.N`.

`-keepaspect, -nokeepaspect`

Enable/disable keeping aspect ratio of minimap by letterboxing.

`-o <filename.tga>`

Sets output file name.

`-minmax [Xmin Ymin Zmin Xmax Ymax Zmax]`

Overrides map dimensions and sets the size manually.

`-gray, -black, -white`

Write as white-on-black, black alpha or white alpha image.

`-boost <N.N>`

Sets contrast boost to `N.N`.

`-brightness <N.N>`

Sets brightness to `N.N`

`-autolevel, -noautolevel`

Enable/disable automatic brightness and contrast adjustment based off height.

## Scale

Usage: `-scale [-tex] [-spawn_ref <N.N>] <N.N | XN.N YN.N ZN.N> [-v] <path/to/map.bsp>`

Scales a compiled BSP by the factor of `N.N`. A scale of __0.5__ will halve the size of the map, while a scale of __2.0__ will double the size. When `-tex` is used, texture lock will be disabled when scaling. When `-spawn_ref` is used, spawnpoints, angles, `func_door` lips and `func_plat` heights are scaled by `N.N`. This is a solitary switch and only allows path to a compiled BSP.

## Subdivisions

Usage: `-subdivisions <N>`

Sets patch mesh subdivision amount to `N`.

## Threads

Usage: `-threads <N>`

Limits CPU usage (not the actual threads) to what would be maximum usage of `N` threads. Linux users must set `-threads` manually to utilize multi-threading.

## V

Usage: `-v`

Enables verbose mode, giving more information about what the compiler is doing. Always use this.

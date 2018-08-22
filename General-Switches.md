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

Defines the base path of the game directory, usually should be set as a game installation path where the game engine resides. You can define up to __10__ custom paths, each definition starting with `-fs_basepath`. Each of the path will be concatenated with default base game directory (eg. `baseq3`) and any manually set `-fs_game` option to generate final path to the game assets.

Example usage:  
* `-fs_basepath ~/games/ioquake3`
* `-fs_basepath C:/games/ioquake3`

## FS_Forbiddenpath

Usage: `-fs_forbiddenpath <directory>`

Ignores specific directory names and pak files. You can define up to __64__ of these, each definition starting with `-fs_forbiddenpath`. You can also use wildcards: `*` to match any string, or `?` to match any single character.

Example usage:  
* `-fs_forbiddenpath baseq3`  
    Forbids reading any assets from default base directory for `quake3`.
* `-fs_forbiddenpath *main`  
    Forbids reading any assets from any directory that ends with `main`.

## FS_Game

Usage: `-fs_game <directory>`

Enables support for loading assets from game mod directory in addition to base game directory. You can define up to __10__ of these, each definition starting with `-fs_game`. Provded paths are then concatenated with each `-fs_basepath` to generate final path to the game assets. For each game, default game directory is set automatically, eg. `baseq3`.

## FS_Home

Usage: `-fs_home <path/to/home>`

Sets user home path. It does not being used as an assets path by itself, but rather as an auxiliary path to resolve `fs_homebase`. By default this path is set automatically. On `linux` this refers to `HOME` environment variable. On `windows` dot is used. Nevertheless you can use it on any platform to specify auxiliary directory where `fs_homebase` will be attached to. The created path is processed first in order and counted towards `fs_basepath` limit.

Example usage:  
* `-fs_home /home/user -fs_homebase ioquake3` -> `/home/user/ioquake3`  
* `-fs_home /home/user/. -fs_homebase .q3a` -> `/home/user/.q3a`  
* `-fs_home C:/Users/user/Documents -fs_homebase ETLegacy` -> `C:/Users/user/Documents/ETLegacy`

On linux `fs_home` can be omitted:  
* `-fs_homebase .q3a` -> `/home/user/.q3a`  

But if you specify one, and need to include `fs_homebase` directory that starts with dot, make sure `fs_home` ends with `/.`, because `fs_homebase` always trims any leading dot. (You can actually set double dot to resolve this.)  
* `-fs_home /home/user -fs_homebase .q3a` -> `/home/user/q3a`  
* `-fs_home /home/user/. -fs_homebase .q3a` -> `/home/user/.q3a`  
* `-fs_home /home/user -fs_homebase ..q3a` -> `/home/user/.q3a`

## FS_Homebase

Usage: `-fs_homebase <path>`

Specifies a path to base directory relatively to `fs_home` path, eg. `.q3a`. The final path is processed first in order and counted towards `fs_basepath` limit. See more information in `fs_home`.
    
Example usage:  
* `-fs_homebase .q3a` -> `/home/user/.q3a`

## FS_Homepath

Usage: `-fs_homepath <path/to/home/base>`

Specifies absolute path to home base path. This is counted towards `-fs_basepath` limit. This does not differs from `-fs_basepath` except that the path is processed first in order.

Example usage:  
* `-fs_homepath /home/user/.q3a`
* `-fs_homepath C:/Users/user/Documents/ETLegacy`

## FS_Nobasepath

Usage: `fs_nobasepath`

Ignores all base paths including the ones that are set automatically, except home base path.

## FS_Nohomepath

Usage: `fs_nohomepath`

Ignores home base path, including the one set automatically, eg. `~/.q3a` for quake3.

## FS_Pakpath

Usage: `fs_pakpath <path/to/folder>`

Adds folder to read pak files from. You can define up to __200__ of these, each definition starting with `-fs_pakpath`.

Example usage:  
* `-fs_pakpath /home/user/.q3a/baseq3`

## Game

Usage: `-game [id]`

Loads pre-defined settings for specified game. Defaults to `quake3`.

Supported games:

| id              |   Game                          |
| ----------------|---------------------------------|
| darkplaces      |   DarkPlaces                    |
| dq              |   Deluxe Quake (DarkPlaces)     |
| ef              |   Elite Force                   |
| et              |   Enemy Territory (Wolfenstein) |
| etut            |   Urban Terror (ET)             |
| ja              |   SW Jedi Academy               |
| jk2             |   SW Jedi Knight II             |
| nexuiz          |   Nexuiz (DarkPlaces)           |
| prophecy        |   Prophecy (DarkPlaces)         |
| qfusion         |   Qfusion                       |
| quake3          |   Quake III Arena               |
| quakelive       |   Quake Live                    |
| reaction        |   Reaction Quake 3              |
| sof2            |   Soldier of Fortune II         |
| tenebrae        |   Tenebrae 2 Engine             |
| tremulous       |   Tremulous                     |
| unvanquished    |   Unvanquished                  |
| wolf            |   Return to Castle Wolfenstein  |
| xonotic         |   Xonotic                       |

## Help

Usage: `-help, -h, --help, -help [bsp, vis, light]`

Prints general or stage usage information.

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

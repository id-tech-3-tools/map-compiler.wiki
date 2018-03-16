## Approx

Usage: `-approx <N>`

Sets lightmap approximation tolerance to `N`. Surfaces where the difference between luxel and vertex data is less than `N` will be vertex lit. Valid range is __0-255__.

## Area & areascale

Usage: `-area, -areascale <N.N>`

Scales area (surface) lights by factor of `N.N`.

## Border

Usage: `-border`

Creates debugging border around lightmaps.

## Bounce

Usage: `-bounce <N>`

Calculates radiosity lighting through `N` bounces.

## Bouncegrid

Usage: `-bouncegrid`

Allows radiosity light to affect lightgrid.

## Bounceonly

Usage: `-bounceonly`

Only stores radiosity lighting in lightmaps. Direct light is discarded.

## Bouncescale

Usage: `-bouncescale <N.N>`

Scales radiosity lighting by factor of `N.N`.

## BSPFile

Usage: `-bspfile <path/to/map.bsp>`

Selects `.bsp` file to read and write to.

## Cheap

Usage: `-cheap`

Stops calculating light on a sample after it exceeds `( 255 255 255 )`. Also sets `-cheapgrid`.

## Cheapgrid

Usage: `-cheapgrid`

Stops calculating light on a sample after it exceeds `( 255 255 255 )`, but only for lightgrid.

## Compensate

Usage: `-compensate <N.N>`

Scales back lightmap values by 1/`N.N`.

## CPMA & forcevertex

Usage: `-cpma, -forcevertex`

Enables full vertex lighting calculations including occlusion for all surfaces, including lightmapped ones. Does not make any visual difference on engines that don't support full vertex lighting mode.

## Dark

Usage: `-dark`

Darkens lightmap edges. Ends up looking like a very subtle occlusion pass.

## Debug

Usage: `-debug`

Marks the lightmaps according to the cluster: unmapped clusters get yellow, occluded ones get pink, flooded ones get blue overlay color, otherwise red.

## Debugaxis

Usage: `-debugaxis`

Colors the lightmaps according to the lightmap axis. Nearly identical to `-debugnormals`, except doesn't calculate any lighting for vertex lit surfaces.

## Debugcluster

Usage: `-debugcluster`

Colors the lightmaps according to the index of the cluster.

## Debugdeluxe

Usage: `-debugdeluxe`

Show deluxemaps on lightmaps.

## Debugnormals

Usage: `-debugnormals`

Colors the lightmaps according to the direction of the surface normal. Nearly identical to to `-debugaxis`, except calculates lighting for vertex lit surfaces.

## Debugorigin

Usage: `-debugorigin`

Colors lightmaps based on the luxel origin relative to the raw lightmap's bounding box.

## Debugsurface & debugsurfaces

Usage: `-debugsurface, -debugsurfaces`

Colors lightmaps according to the index of the surface.

## Deluxe & deluxemap & nodeluxe

Usage: `-deluxe, -deluxemap, -nodeluxe`

Enable/disable deluxemapping for engines that support it.

## Deluxemode

Usage: `-deluxemode <N>`

Sets deluxemapping mode: 

* __0__ = modelspace deluxemaps (default)
* __1__ = tangentspace deluxemaps

## Dirtdebug & debugdirt

Usage: `-dirtdebug, -debugdirt`

Stores dirtmaps as lightmaps for debugging.

## Dirtdepth

Usage: `-dirtdepth <N.N>`

Sets maximum dirtmapping depth check to `N.N` game units. Default is __128__.

## Dirtgain

Usage: `-dirtgain <N.N>`

Sets dirtmapping exponent to `N.N`. Smoothens out occlusion fade at the cost of intensity.

## Dirtmode

Usage: ` -dirtmode <N>`

Sets dirtmapping mode:

* __0__ = Ordered direction (default)
* __1__ = Randomized direction

## Dirtscale

Usage: `-dirtscale <N.N>`

Scales dirtmapping darkenss factor by `N.N`.

## Dirty

Usage: `-dirty`

Enables ambient occlusion, or "dirtmapping". Approximates light attenuation due to occlusion, making less visible areas such as dark corners and small cracks darker.

## Dump

Usage: `-dump`

Dumps radiosity lighting into numbered prefab MAP files. These files do not contain `worldspawn`, so they can only be imported to other maps.

## Export

Usage: `-export`

Exports internal lightmaps while keeping them in BSP as well. Not to be confused with `-external`.

## Exposure

Usage: `-exposure <N.N>`

Alternative to standard q3map2 light normalization, using exponential scaling. Good starting value is __255__. Higher values tone down overbright spots, while lower values increase overall brightness.

## External

Usage: `-external`

Lightmaps will be saved as external `.tga` images, instead of internal BSP lightmaps. Not to be confused with `-export`.

## Extradist & lightnudge

Usage: `-extradist, -lightnudge <N.N>`

Moves light sources from each sample or point by `N.N`, decreasing the overall contribution of the light sources. Results in dimmer lights. Does not affect sun(s). Only applies to surfacelights if `-faster` is used.

## Extravisnudge

Usage: `-extravisnudge`

Nudges luxel origins to a better VIS cluster.

## Fast

Usage: `-fast`

Enables fast mode for area (surface) lights. Don't be confused by the name; `-fast` is perfectly fine to use for final compiles, it only really makes area lights a bit dimmer. Also sets `-fastbounce` and `-fastgrid`.

## Fastbounce

Usage: `-fastbounce`

Enables fast mode, but only for radiosity light.

## Faster

Usage: `-faster`

Enables faster mode for area (surface) lights. Also sets `-fastbounce` and `-fastgrid`.

## Fastgrid

Usage: `-fastgrid`

Enables fast mode, but only for lightgrid.

## Fill

Usage: `-fill`

Fills lightmap colors from surrounding pixels to improve JPG compression. Takes a long time, do not use for `.tga` lightmaps.

## Filter

Usage: `-filter`

Applies gaussian blur to lightmaps. Provides decent, fast smoothing of shadows, but doesn't look as good as `-samples`.

## Floodlight & nofloodlight

Usage: `-floodlight, -nofloodlight`

Enable/disable floodlighting. Default value is `( 0.94 0.94 1.0 1024 128 )` ( R G B Distance Intensity ). Floodlighting is automatically enabled if `_floodlight` key is set in worldspawn, so `-floodlight` switch is really only useful for setting the default values.

## Gamma

Usage: `-gamma <N.N>`

Sets lightmap gamma to `N.N`.

## Gridambientdirectionality

Usage: `-gridambientdirectionality <N.N>`

Trades off ambient light in favor of directional light in lightgrid. Higher values reduce ambient light, and increase directional light. Default is __0.0__. Low limit is __-1.0__. If `-gridambientdirectionality` is higher than `-griddirectionality`, the latter will be set to same value.

## Gridambientscale

Usage: `-gridambientscale <N.N>`

Scales the ambient light of lightgrid by factor of `N.N`.

## Griddirectionality

Usage: `-griddirectionality <N.N>`

Trades off directional light in favor of ambient light in lightgrid. Lower values reduce directional light, and increase ambient light. Default is __1.0__, which is the upper limit. If `-griddirectionality` is lower than `-gridambientdirectionality`, the latter will be set to same value.

## Gridscale

Usage: `-gridscale <N.N>`

Scales the lightgrid brightness by factor of `N.N`. Affects both directional and ambient light.

## Lightanglehl

Usage: `-lightanglehl`

Enables [Half Lambert](https://developer.valvesoftware.com/wiki/Half_Lambert) lighting attenuation. Does not affect surfacelights.

## Lightmapdir

Usage: `-lightmapdir <path/to/folder>`

Sets folder to store external lightmaps into. Default is `mapname`.

## Lightmapsearchblocksize

Usage: `-lightmapsearchblocksize <N>`

Sets lightmap search blocksize to `N` for engines that support lightmap merging.

## Lightmapsearchpower

Usage: `-lightmapsearchpower <N>`

Sets lightmap search power to `N` for engines that support lightmap merging.

## Lightmapsize

Usage: `-lightmapsize <N>`

Sets lightmap size to `N * N`. Setting this to higher than the game default lightmap size is (__128 * 128__ for most games) will automatically set `-external`.

## Lightsubdiv

Usage: `-lightsubdiv <N.N>`

Sets light subdivision for area (surface) lights to `N.N` game units. Default is __999__.

## Lomem

Usage: `-lomem`

Enables much, much slower but less memory intensive light calculations. Only use this if you are getting `safe_malloc` errors due to running out of RAM.

## Lowquality

Usage: `-lowquality`

Enables low quality floodlighting. Currently broken, and just disables floodlighting completely.

## Minsamplesize

Usage: `-minsamplesize <N>`

Sets minimum lightmap sample size to `N`. Power of 2 values recommended.

## Nocollapse

Usage: `-nocollapse`

Disables collapsing of identical lightmaps. Required for styled lights; automatically set when any styled lights are present in a map.

## Nofastpoint

Usage: `-nofastpoint`

Disables automatic fast mode for point lights.

## Nofloodstyles

Usage: `-nofloodstyles`

Disables floodlighting on styled lightmaps.

## Nogrid

Usage: `-nogrid`

Disables lightgrid calculation, making all entities fullbright.

## Nolightmap

Usage: `-nolightmap`

Disables lightmap baking, forcing all surfaces vertex lit.

## Nolightmapsearch

Usage: `-nolightmapsearch`

Disables lightmap optimization, resulting in sequential lightmaps.

## Normalmap

Usage: `-normalmap`

Colors the lightmaps according to the direction of the surface normal. Same as `-debugnormals`.

## Nosurf

Usage: `-nosurf`

Disables shadow tracing against surfaces, and only uses BSP nodes for shadows.

## Notrace

Usage: `-notrace`

Disables shadow occlusion, resulting in no shadows cast.

## Patchshadows

Usage: `-patchshadows`

Enables shadow casting of patch meshes.

## Point & pointscale

Usage: `-point, -pointscale <N.N>`

Scales all point (entity) lights by `N.N`.

## Q3

Usage: `-q3`

Enables Quake 3 lighting model (non-linear default).

## Randomsamples

Usage: `-randomsamples`

Makes `-samples` use adaptive random subsampling by randomly selecting luxels. Values __1-4__ for `-samples` can be used to define quality presets.

## Rawlightmapsizelimit

Usage: `-rawlightmapsizelimit <N>`

Limits raw lightmap size to `N * N` pixels.

## Samples

Usage: `-samples <N>`

Enables adaptive supersampling of shadow edges with `N` samples per lightmap texel.

## Samplescale

Usage: `-samplescale <N>`

Scales lightmap sample size (`-samplesize`) by `N`. Note that since this is an integer value, it can only be used to increase `-samplesize`, thus making lighting quality worse.

## Samplesize

Usage: `-samplesize <N>`

Sets lightmap sample size to `N`. Value indicates how many in-game units one lightmap pixel equals to. Power of 2 values recommended. `-samplesize` switch must be present in both BSP and light stages to have any effect.

## Samplessearchboxsize

Usage: `-samplessearchboxsize <N>`

Multiplies the search box size of adaptive supersampling (`-samples`). Valid range is __1-4__.

## Scale

Usage: `-scale <N.N>`

Scales all lights by `N.N`.

## Shade

Usage: `-shade`

Enables phong shading.

## Shadeangle

Usage: `-shadeangle <N.N>`

Enables phong shading with a breaking angle of `N.N` degrees.

## Sky & skyscale

Usage: `-sky, -skyscale <N.N>`

Scales sky/sunlights by `N.N`.

## Spherical & sphericalscale

Usage: `-spherical, -sphericalscale <N.N>`

Scales spherical point (entity) lights by `N.N`.

## Spot & spotscale

Usage: `-spot, -spotscale <N.N>`

Scales spot point (entity) lights by `N.N`.

## Srffile

Usage: `-srffile <path/to/file.srf>`

Selects `.srf` file to read.

## sRGB & nosRGB

Usage: `-sRGB, -nosRGB`

Enable/disable sRGB color mode for lightmaps, textures and light colors.

## sRGBcolor & nosRGBcolor

Usage: `-sRGBcolor, -nosRGBcolor`

Enable/disable sRGB color mode for light colors.

## sRGBlight & nosRGBlight

Usage: `-sRGBlight, -nosRGBlight`

Enable/disable sRGB color mode for lightmaps.

## sRGBtex & nosRGBtex

Usage: `-sRGBtex, -nosRGBtex`

Enable/disable sRGB color mode for textures (used for radiosity).

## Style & styles, nostyle & nostyles

Usage: `-style, -styles, -nostyle, -nostyles`

Enable/disable lightstyles.

## Sunonly

Usage: `-sunonly`

Only calculates sun light into the map.

## Super & supersample

Usage: `-super, -supersample <N>`

Enables ordered-grid supersampling with `N` samples per lightmap texel. Much slower than `-samples`.

## Thresh

Usage: `-thresh <N.N>`

Sets recursive triangle subdivision threshold to `N.N`. Final length of triangle side is `-thresh * -samplesize`. Lower values of `-thresh` are used to increase quality of phong shading and normal mapping. Valid range is __1.0 - 0.0__. Default is __1.0__.

## Trianglecheck

Usage: `-trianglecheck`

Nudges luxels to their original triangle.

## Trisoup

Usage: `-trisoup`

Converts brush faces into triangle soup.

## Wolf

Usage: `-wolf`

Enables wolf lighting model (linear default).

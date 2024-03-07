## Changes

### Moving things around
- Deleted App-dashboard content and all files. We do not need this folder here.
- Renamed `data` folder to `data-clean` to be more specific
- Moved figures folder from `data` (now `data-clean`) to the project's directory. Output figures deserve their own directory
- Created a `scripts` folder this is to make a distinction between scripts that achieve something vs function scipts. Each scrips that has it's won function lives inside the `R` folder. All "action" or analytical scripts live under `scripts`.
- Deleted the `downloadScripts` folder and renamed `ecologicalAssests.R` to downloadsEcologicalAssests.R` and moved this file to the `scripts` folder. This way, we only have data in the `data-raw` folder` and all scripts are in the `scripts` folder.
- Moved `leveeCorrectionScripts` and `overlappingPolygons` folders into the `scritps` folder to keep all scripts together.
- Renamed `overlappingPoligons.R` to `overlappingPoligonsExploration.R` to make the name of the file more descriptive of the content of the script. Moved file into the `overlappingPolygons` folder to keep things about a topic together.

### `.gitignore`
- Fixed file path to match new folder's name (`data-clean`)

### README
- Added description about the project, repo organization listing all directories and files, plus description on how to run things.


## Running Scripts

### `downloadsEcologicalAssets.R`
- R failed in downloading Protected Ares shapefiles. Error: out of 60 seconds was reached.
- Error unzipping `i07-habitat-delta-1977` (I think it has to do with file paths of where the original file is downloaded). However, the `habitatDelta1977` folder with shapefiles is in the repo, so I was able to run line 60, 62 and 71.
- subsidence data. Error: HTTP status was "404 Not Found".
- line 102 Groundwater sustainability: reads csv from source, but dataframe is not saved into an object.
- Native Species Richness: Files are in the repo. Updated file path to make it reproducible and not based on Trinh's machine.
- Error trying to download Suisun March data, but data i in the repo. Same error as with Habitat Delta 1977.

### `leveeCorrectionScripts`

#### `leveeFixRules.R` (creates levee areas shapefile and .RData)
- Fixing file path to `boundaryPolygons.R` (line 236)
- Fixing file path to save clean data to the `data-clean` folder. (line 294)

#### `leveeeFix.R` (creates Fixed levees shapefiles)
- Fixing file path to save clean data to the `data-clean` folder. (lines 1129, 1134, 1242)


### overlappingPolygon
- No issues tunning the exploration script

#### `managedWetlands.R`
- `managedWetlands` data not found -- THIS LIVES IN SHARE POINT - CONSIDER PUBLISHING TO KNB AND HAVE A REPRODUCIBLE WAY OF READING IN THE DATA INTO THIS PROJECT.
- Fixed file path to clean data (line 24)




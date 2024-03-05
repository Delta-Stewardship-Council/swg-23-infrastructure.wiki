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


## Tunning Scrips

### `downloadsEcologicalAssets.R`
- 







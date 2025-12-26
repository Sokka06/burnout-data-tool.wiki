## VDB
VDB files store many variables used in the game, vehicle parameters, sounds, score, etc.

Burnout 3 stores values for every vehicle found in the game inside the main VDB file, while Burnout 4 stores them inside a smaller VDB section in the vehicle's BGV file. Every vehicle stores values related to it's handling, engine/transmission, physics.

Values in the VDB are accessed using hash values during runtime.
The hash values is calculated by a hashing function that combines a name, path and filename strings. 
There's an example below of the strings used to calculate a hash value for an entry.

### Structure
#### Header
The header stores:
- Version/type of the VDB (always '2').
- Count of default values.
- Unknown count. Seems to match the amount of Vectors stored in the Values section.
- Count of File Defs.
- Offset to the beginning of File Defs section.

#### Default Values
Default Values section stores entries with a hash value and a raw int32 value.

The hash value is used to find it during runtime from the list of entries.

The raw int32 value can represent a bool, int, float or a pointer (address) to a Vector3 or an array stored in the Values section. 
In Burnout Revenge's prototype build, there's evidence that callback's could be stored as a pointer, but it may have been unused.

#### Values
The Values section stores values with more elements than one, such as Vector3 values and arrays of floats or ints.<br>
They're accessed during runtime with pointers to their address in the file.

#### File Defs
File Defs section stores a list of hash values and a bool.

The hash value is calculated from a filename, for example in Burnout 3's VDB: `../Export/ValueDB/Score.cfg` = `-1855381442`.

The bool value for every entry is usually set to true.

### Exporting
`bdtool.exe vdb export "path/to/vdb.bin" "path/to/vdb.yaml"`

A VDB file can be exported to YAML either in the default `raw` format or a more readable `dto` format.
You can specify which format to use by using the `--format` option.

### Importing
`bdtool.exe vdb import "path/to/vdb.yaml" "path/to/vdb.bin"`

An exported YAML file can be converted back to the original bin/xml format with the above command.

Remember to specify the format using `--format`, if the VDB was exported in other format than the default `raw` format.

Also remember to specify the endian of the file with the `--endian` option if needed; use small endian for PS2 and Xbox-era games and big endian for Xbox 360.

### Definitions
VDB Definition files are YAML files that can be used to give VDB entries more information when exporting a VDB file to YAML using the `dto` format.

They are not *needed* to be able to export/import VDB files, but they help you by mapping readable names to the many, *many*, different variables in the VDB, which makes finding and editing the them much easier.

They can supply the name, path, fileName fields, as well as data type to the exported YAML VDB file.

### Using VDB Definition files
When exporting a VDB with the `--format dto` option, you can supply a path to the definition file with `--definitions "path/to/definitions.yaml"` option.

For example:<br>
`bdtool.exe vdb export "path/to/vdb.bin" "path/to/vdb.yaml" --format dto --definitions "path/to/vdb_definitions.yaml"`

Example definition files for the release versions of Burnout 3 and 4 can be found [here](https://github.com/Sokka06/burnout-data-tool/tree/main/definitions). Please note that Burnout games store *a lot* of values into the VDB file, so some definitions may be still missing.

### Adding new definitions
To add new definitions, you need to figure out the hash value, and to figure out the hash value, you need to find the exact `name`, `path` and `filename` strings that are used to calculate the hash.

Once you have the `name`, `path` and `fileName` strings, you can use the `tools hashname` command to convert them to a hash value.

For example, using the command `bdtool.exe tools hashname "Mass (Kg)" "Physics/Vehicle" "../Export/ValueDB/VehiclePhysics/COMPCAR1.cfg"`, will give you a value of `1803659936`.

To find the strings, open the game's executable file with a reverse-engineering software, such as Ghidra. 

You can look for data values that end with `.cfg` and look at the functions that use them.

For example in Burnout Revenge, many vehicle related values are registered in `CB4DrivableVehiclePhysicsAttribs::Register` and `CB4VehiclePhysicsAttribs::Register` functions.

Inside these functions, there are calls to different `GtComms::CGtCommsDatabase::AddEntry` functions.
There's a different function for values types, such as bool, int, float, vector3.

Another way to find these values is by running the game in PCSX2 and setting breakpoints to those functions in the debugger and looking at the parameter or return registries, and see which memory addresses they point to.

## VList
VList contains the list of vehicles as well as some other data, which varies between games.

TODO: add more info...

### Exporting

### Importing

## BGV
BGV or BTV files are used to store vehicle data, such as the meshes, deformation data, textures, wheels and so on.

Burnout Revenge, and games based on it, also store a small VDB section containing the vehicle's parameters into the file.

Xbox 360 BGV/BTV files are compressed with ZLib, use `bdtool.exe tools zlib` commands to compress and uncompress the file.

More info about the structure of these files:
- [Burnout 3 Vehicle Data](https://burnout.wiki/wiki/Vehicle_Data/Burnout_3)
- [Burnout 4 Vehicle Data](https://burnout.wiki/wiki/Vehicle_Data/Burnout_Revenge)
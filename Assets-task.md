Create `struct` to load (image) assets from `xcassest` bundle.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `assests`
- `output`: required, type `String`, reference path from project root folder; file to write output.

## Output:

Create `struct` with name `<Project class prefix><xcasset bundle name>`, nested `struct` for each sub-folder and so-on. Every (image) asset is a computed `static var` of `struct` which uses `#imageLitteral(resourceName:)` to load.

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Build project. Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).

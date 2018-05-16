Create func to load view from Storyboard; enum of Storyboard & Xib name; also cell/segue identifier enum found in storyboard.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `xib`
- `output`: required, type `String`, reference path from project root folder; file to write output.

## Output:

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Build project. Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).
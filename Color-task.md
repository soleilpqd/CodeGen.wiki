Search any `.colorset` from specified path and generate Swift code for colors. It create ColorList to allow pick color in UI Editor if `codegen.plist` has configuration.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `color`
- `input`: optional, type `String`, reference path from project root folder; `.xcassets` bundle which contains `.colorset`.
- `output`: required, type `String`, reference path from project root folder; file to write output.
- `list`: optional, type `String`. Name of ColorList will be created. If it is empty, name of `.xcodeproj` will be used (eg. `xxx` from `xxx.xcodeproj`). Don't add this key if you don't want to create ColorList.
- `check_use`: optional, type `Boolean`; if `YES`, search in `swift` files to check that the generated color is used.
- `check_same`: optional, type `Boolean`; if `YES`, check that 2 colors have same components values.

Example:

```
type: color
input: MyProject/Assets.xcassets
outout: MyProject/Common/MyColors.swift
list:
```

## Output:

### Color:

Create `Struct` under `extension UIColor`. A `Struct` is generated for each assets folder. `Struct` may be nested as structure of assets folders. Only child `Struct` of `UIColor` has prefix from project class prefix.

### Color2:

Create `struct` same as **Color** above (but not under `UIColor` extension). Add a flag that allows you to force `struct` to return color by appearance mode (light, dark).

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Add `colorset` under `input`. `input` may be the default `Assests.xcassets` or a separated `xcassets` bundle. Note that the output may be diffent if the `input` is included in target or not.
- Build project. Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).
- Color Swift code of each color is a computed property of `UIColor` extension. Its name is build with format `<Class Prefix>.lowercase + ColorSet.Name.removeSpaceChar`. You can find `Class prefix` in **Project Settings** tab **General** (generated code also uses **Tab Width** & **Indent Width** from there to make indentation). ColorSet name should not contain special characters (but can contain Space) and should be capitalized.
- If your project supports only iOS 11, you can use directly Color Name in UI Editor.
- Otherwise, you should specify `list` in `codegen.plist`. In UI Editor, click on Color button to show **Color Picker** dialog as tradition, navigate to 3rd tab, select Color List in drop-down button (you may have to restart **Xcode** to new-created ColorList appear).
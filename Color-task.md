# Color task

Search any `.colorset` from specified path and generate Swift code for colors. It create ColorList to allow pick color in UI Editor if `codegen.plist` has configuration.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `color`
- `input`: required, type `String`, reference path from project root folder; folder where to begin search for `.colorset`.
- `output`: required, type `String`, reference path from project root folder; file to write output.
- `list`: optional, type `String`. Name of ColorList will be created. If it is empty, name of `.xcodeproj` will be used (eg. `xxx` from `xxx.xcodeproj`). Don't add this key if you don't want to create ColorList.

Example:

```
type: color
input: MyProject/Assets.xcassets
outout: MyProject/Common/MyColors.swift
list:
```

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Add `colorset` under `input`. If your project support only iOS 11, you can use the default `Assests.xcassets` for `input`. Otherwise, I suggest to create new `Colors.xcassets` into project (but uncheck **Target** to exclude it from build).
- Build project. Color Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).
- Color Swift code of each color is a computed property of `UIColor` extension. Its name is build with format `<Class Prefix>.lowercase + ColorSet.Name.removeSpaceChar`. You can find `Class prefix` in **Project Settings** tab **General** (generated code also uses **Tab Width** & **Indent Width** from there to make indentation). ColorSet name should not contain special characters (but can contain Space) and should be capitalized.
- If your project supports only iOS 11, you can use directly Color Name in UI Editor.
- Otherwise, you should specify `list` in `codegen.plist`. In UI Editor, click on Color button to show **Color Picker** dialog as tradition, navigate to 3rd tab, select Color List in drop-down button (you may have to restart **Xcode** to new-created ColorList appear).

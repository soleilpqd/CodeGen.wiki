# How to use

- Build **CodeGen** project.
- Navigate to `Products` folder, copy executable file `CodeGen` to root folder of your project (next to file `xxx.xcodeproj`).
- Open your project, create file `codegen.plist` at project root filer. Remember to uncheck the **Targets** (because this file is used to configure how **CodeGen** works). Edit it to configure (`codegen.plist` is described below).
- On your **Project Settings**, tab **Build Phases**, create **New Run Script Phase**, drag it above **Compile Sources** (also **Swiftlint** if you use it) (you can rename it to identify). Input into textview (black textview) `./CodeGen`.

## `codegen.plist` structure:

- Root is an array of dictionaries.
- Each dictionary is a task configurations. Dictionary must contain at least key `type` with value type `String` describing type task. Other key-value pairs depend on task type.
- Currently available tasks:
  - [`color` & `color2`](https://github.com/soleilpqd/CodeGen/wiki/Color-task): Generate Swift code for colors from `xxx.xcassets`, also create ColorList to pick in UI Editor.
  - [`resource`](https://github.com/soleilpqd/CodeGen/wiki/Resource-task): Generate Swift code to access path/url of resource files.
  - [`string`](https://github.com/soleilpqd/CodeGen/wiki/String-task): Generate Swift code from Strings file to get `String`/`NSAttributedString`/`URL`/`enum`.
  - `image_usage`: check that images name in `#imageLiteral(resourceName: "...")` and `UIImage(named: "...")` exits; check images in `Copy Bundle Resources` phase (`.jpg`, `.png`) and image asset in `.xcassets` bundle is used in these 2 functions.
  - [`xib`](https://github.com/soleilpqd/CodeGen/wiki/Storyboad-and-Xib-task): Create func to load view from Storyboard; enum of Storyboard & Xib name; also cell/segue identifier enum found in storyboard.
  - [`assets`](https://github.com/soleilpqd/CodeGen/wiki/Assets-task): map your (image) assets in `.xcassets` bundle into `struct` source code.

## `Sample` project:

This is the example of app outputs but not configured the script to auto-generate. To generate code, run directly the `CodeGen` project from Xcode.
# How to use

- Build **CodeGen** project.
- Navigate to `Products` folder, copy executable file `CodeGen` to root folder of your project (next to file `xxx.xcodeproj`).
- Open your project, create file `codegen.plist` at project root filer. Remember to uncheck the **Targets** (because this file is used to configure how **CodeGen** works). Edit it to configure (`codegen.plist` is described below).
- On your **Project Settings**, tab **Build Phases**, create **New Run Script Phase**, drag it above **Compile Sources** (also **Swiftlint** if you use it) (you can rename it to identify). Input into textview (black textview) `./CodeGen`.

## `codegen.plist` structure:

- Root is an array of dictionaries.
- Each dictionary is a task configurations. Dictionary must contain at least key `type` with value type `String` describing type task. Other key-value pairs depend on task type.
- Currently available tasks:
  - [`color`](https://github.com/soleilpqd/CodeGen/wiki/Color-task): Generate Swift code for colors from `xxx.xcassets`, also create ColorList to pick in UI Editor.

# Resource task

Create `Struct` to get ulr/path from resource files in `Copy Bundle Resources` building phase.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `resource`
- `no_sub_dir`: optional, type `Number (Bool)`. Default `NO`. If `YES`, app does not generated nested `Struct`.
- `output`: required, type `String`, reference path from project root folder; file to write output.
- `exts`: required, type `Array of String`. List of file extensions to generate code.

## Output:

Create a `Struct` with name `<Project class prefix>Resources`, a nested `Struct` name `Resource` to access url/path of resource file. App generates `Struct` `var` with type `Resource` for each resource file.

With the resource files imported into project as `folder references` (blue icon in project tree):
- If `no_sub_dir` is `NO`, for each folder app generates a nested `Struct`.
- If `no_sub_dir` is `YES`, app uses full path to generate `var` name.

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Build project. Color Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).

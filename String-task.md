Create `String` `static` computed `var`/URL/`enum` from `.strings` file.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `string`
- `input`: required, type `String`, name of `.strings` file. e.g. `Localizable.strings`.
- `output`: required, type `String`, reference path from project root folder; file to write output.
- `output_type`: required, type `String`. Type of code to be generated. Valid values:
  - `string`: generate a `Struct` with name `<Class prefix><'.strings' file name without extension` under `extension String`. For each key in `.strings` file, app generates a computed `static var`. If content of key contains `%@`, app generates a function instead. This function has parameters to allow create `String` with method `String(format: ...)`.
  - `url`: similar with `output_type` `string` but generated code return `URL`. Note that generated code makes `fatalError` if `URL(string:)` fails.
  - `enum`: generate `enum` with a convert-to-string function. Read key `names` below!
  - `check`: generate none of code (so this `output_type` does not require keys `input` & `output`). This validates string files about: same keys in same file; same values in same language (same files or different files); string content of the key in different languages has same number of `%@`.
- `attr_prefix`: optional for `output_type` `string` only, type `String`. If string key has this prefix, generate `var`/`function` which returns `NSAttributedString`. The content of string key should be HTML string.
- `bases`: optional for `output_type` `url` only, type `Dictionary [String: String]`. Dictionary key is prefix and dictionary value is base domain. If string key has the prefix, the result URL is made by domain + string content.
- `names`: required for `output_type` `enum`, type `Dictionary [String: String]`. Dictionary key is the `enum` name (app will append class prefix in generated code). App generates a `enum` `case` for each String key having the prefix (app removes the prefix in `case` name).

## Output:

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Build project. Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).
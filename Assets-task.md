Create `struct` to load (image) assets from `xcassest` bundle.

## `codegen.plist` dictionary key-value pairs:

- `type`: = `assests`
- `output`: required, type `String`, reference path from project root folder; file to write output.
- `suffix`: optional, type `[String]`; list of suffix in image names (see below).

## Output:

Create `struct` with name `<Project class prefix><xcasset bundle name>`, nested `struct` for each sub-folder and so-on. Every (image) asset is a computed `static var` of `struct` which uses `#imageLitteral(resourceName:)` to load.

If `suffix` is specified, eg. `["_foo"]`:

- Places images `abc`, `abc_foo` in same folder in Assets.
- Output will have an enum like:

```
enum XXXAssetsSuffix {
    case foo
    
    static var current: XXXAssetsSuffix?
}
```

- Output for image:

```
static var abc: UIImage {
	 if let curr = XXXAssetsSuffix.current {
	     switch curr {
	          case .foo:
	              return #imageLiteral(resourceName: "abc_foo")
	     }
	 }
    return #imageLiteral(resourceName: "abc")
}
```

- By setting `XXXAssetsSuffix.current`, we can use different sets of images.
- If there's only `abc_foo`, code is generated as single image as normal.

```
static var abc_foo: UIImage {
    return #imageLiteral(resourceName: "abc_foo")
}
```

Check `Sample` project for example.

## Usage:

- Edit `codegen.plist` as above.
- Create new swift file as `output`.
- Build project. Swift code now is created into the `output` file (its content is replaced, so don't edit it manually).

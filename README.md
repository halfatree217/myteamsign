# My Team Sign: software updates

Every sign checks its own model's file a few times a day:

- `v1/update.json`: model v1 (the prototype, 4 displays)
- `v2/update.json`: model v2 (2 displays, the one for sale)

## Release a new version
1. In the sketch, raise `FW_VERSION` by 1 (e.g. 1 to 2).
2. Arduino IDE: **Sketch > Export Compiled Binary**. The `.bin` lands in the sketch's `build` folder.
3. On GitHub: **Releases > Draft a new release**, tag it `<model>-<version>` (e.g. `v2-2`), attach the `.bin`.
4. Edit that model's `update.json`: set `"version"` to the new number and `"bin"` to the release file's link.

Signs pick it up within 6 hours and install it at night (or right away with the Install button).

## One customer only
Add their Sign ID (phone page > Software) under `"signs"`:

```json
"signs": {
  "A1B2C3D4E5F6": { "version": 3, "bin": "https://github.com/.../custom.bin", "notes": "Custom sounds" }
}
```

That sign follows its own line; everyone else gets the normal version.

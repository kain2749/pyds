# Asset pipeline

**Status:** proposed v1 contract. Schema implementation is pending.

## Principles

Maintain editable original assets, a versioned manifest and reproducible conversion. Game code references stable asset IDs, not editor-specific absolute paths. Prefer PNG for source images, established map formats where appropriate, and WAV or supported tracker formats for audio. Choose DS output formats based on SDK documentation and actual hardware budgets.

## Manifest

Proposed path: assets/manifest.json. UTF-8 JSON, versioned schema, project-relative paths (forward slashes). Illustrative record; the named asset is not included in this documentation commit.

```json
{
  "schema_version": 1,
  "assets": [
    {
      "id": "unit.operator",
      "kind": "sprite",
      "source": "assets/sprites/operator.png",
      "license": "CC0-1.0",
      "author": "Example author",
      "origin": "https://example.org/asset",
      "conversion": {
        "target": "nds",
        "frame_width": 16,
        "frame_height": 16,
        "color_mode": "4bpp"
      }
    }
  ]
}
```

Required common fields: id (unique, stable), kind (sprite, tileset, portrait, font, music, sound or other documented type), source, license, author, origin and conversion (object, may be empty for a passthrough asset). Original locally created assets should identify the creator and applicable license; preserve separate notices where required. New kind-specific fields must be documented and validated. Unknown schema versions must not be rewritten automatically.

## Conversion

1. Resolve and validate the source path and metadata.
2. Inspect the actual file format and dimensions.
3. Validate target settings against the selected SDK graphics or audio converter. Do not assume all image dimensions or palette layouts are valid DS sprite configurations.
4. Convert using documented tools (for example grit for graphics and the SDK's Maxmod tooling for supported audio).
5. Write generated outputs under the build directory and produce a mapping from asset IDs to generated files or symbols.
6. Make conversion dependent on input content, settings and tool version so changed inputs rebuild correctly.

Specify palette sharing and transparency explicitly where supported. Keep previews separate from runtime outputs. Avoid accidental resampling, automatic palette changes and destructive edits. Use exact toolchain documentation before choosing command-line flags.

## Validation and resource accounting

Check missing paths, duplicate IDs, unsupported formats, invalid frame grids, palette limits and target-specific restrictions. Report decoded sizes, converted sizes and estimated main RAM/VRAM residency separately; disk size is not memory usage. Measure actual runtime residency when instrumentation exists.

Treat estimates as estimates. Palette, sprite, background and VRAM bank limits depend on the selected display mode and configuration.

## Licensing

Record original download/source URLs, author, exact license identifier or text, required attribution and modifications. Review compatibility with the repository license and ROM redistribution separately; an open-source code license does not automatically cover art, fonts or music. Keep necessary notices in distributions and avoid assets of uncertain provenance. CC0 is a useful default for prototype assets, not proof that any arbitrary asset is CC0.

Do not bundle third-party asset packs or ROMs simply because they are publicly downloadable.

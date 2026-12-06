# Localisation

The app currently ships **English only** (commits `8c1bb2d`, `d847bce`
removed Afrikaans/Spanish and fixed a README that still claimed
multilingual support — don't reintroduce that claim without also
reintroducing the localizations). The localisation infrastructure is kept
in place so languages can be added again later. Strings live in a single
`Focal/Localizable.xcstrings` file (Xcode String Catalog format), 92 keys,
`sourceLanguage` and only locale present is `en`.

- All user-facing strings — including UI labels, accessibility labels, and
  accessibility hints — flow through the catalog. English keys without an
  explicit `en` localization use the key itself as the source value
  (standard String Catalog behaviour).
- SwiftUI string literals (`Text("...")`, `.accessibilityLabel("...")`,
  etc.) are automatically resolved as `LocalizedStringKey` and look up the
  catalog.
- String interpolation with `\(variable)` produces a plain `String`, **not**
  a `LocalizedStringKey`. Use `Text("\(variable) key")` (the `Text`
  initialiser) or `String(localized:)` to keep interpolated strings
  localized.
- Plural rules use the `variations.plural` structure in xcstrings with
  `one`/`other` forms. Exactly three keys currently use it:
  `"%lld tasks"`, `"%lld characters remaining"`, `"Maximum %lld characters"`.
- **Adding a language again:** add its code to `knownRegions` in
  `Focal.xcodeproj/project.pbxproj` (only `en` and `Base` are listed now),
  then add a localization for that code under each key in
  `Localizable.xcstrings` (Xcode does this automatically when you select
  the language in the String Catalog editor). Run `xcodebuild` to catch
  missing keys early.


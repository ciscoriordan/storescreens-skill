# Screenshot pipeline

| Responsibility | Tool |
| --- | --- |
| Simulator preparation, XCUITest execution, PNG collection, raw manifest | StoreScreens |
| Layouts, frames, captions, fonts, localization, rendering | Koubou (`kou`) |
| App Store Connect, Apple Ads, uploads, metadata, TestFlight, releases | ASC CLI (`asc`) |

Koubou and ASC CLI are recommendations, not dependencies of StoreScreens. Other screenshot renderers and App Store Connect command-line tools can consume the raw PNGs too. Preserve the application's tooling decisions.

Raw PNG paths are relative to the directory containing StoreScreens' `manifest.json`. Use those images in Koubou's `content` image assets or HTML templates. Keep the application's rendering configuration and templates in source control. Do not reinterpret already reviewed copy while changing tools.

Run `kou generate koubou.yml`, inspect all required output sets, and use `asc screenshots upload --help` for the current upload flags. Both iPhone Duo displays go in one App Store Connect set (ASC CLI `--device-type IPHONE_DUO`, at most 10 per localization), separate from the required 6.9" or 6.5" iPhone set; Koubou renders them with the `iPhoneDuo_Inner`, `iPhoneDuo_Outer`, and matching `_Landscape` sizes and the `iPhone Duo` frames. Upload only after reviewing the images and intended target version. StoreScreens does not run an automatic upload or modify App Store Connect state.

Use the existing App Store Connect credentials with ASC CLI. Do not copy credentials into configuration examples, logs, manifests, or Git history. Existing files under `~/.storescreens/` may remain in place.

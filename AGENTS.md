# analytics-swift

Swift Package (`Segment`) that is Segment's analytics client for iOS, tvOS, watchOS, visionOS,
macOS and Linux. Sources are in `Sources/Segment`, XCTest cases in `Tests/Segment-Tests`, and
sample apps in `Examples/`.

## Commands

Run from the repo root (see `.github/workflows/swift.yml`):

- Build and test (host platform): `swift test`
- iOS tests: `xcodebuild -scheme Segment test -sdk iphonesimulator -destination 'platform=iOS Simulator,name=iPhone 17'`
- Other platforms: the same `xcodebuild -scheme Segment test` with the tvOS, watchOS or visionOS SDK and simulator, as in the workflow.

No linter is configured in the repo; CI runs only the build and tests above.

## Releasing

See `RELEASING.md`.

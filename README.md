# wertytools

SwiftUI iOS 17 diagnostics dashboard by khasanov.

## Build

```bash
brew install xcodegen
cd wertytools
xcodegen generate
xcodebuild -project wertytools.xcodeproj -scheme wertytools -sdk iphoneos -configuration Release CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO build
```

MobileGestalt is intentionally represented as a safe local preference editor. iOS does not provide a public API for modifying system MobileGestalt values, and direct private-framework writes are not suitable for a normal signed app.

# Claude Code Instructions

## Localization

When creating any user-facing hardcoded strings, always append `.localized()` to ensure proper localization support.

```swift
// Correct
let title = "Welcome".localized()
let message = "Please sign in to continue".localized()

// Incorrect - missing localization
let title = "Welcome"
let message = "Please sign in to continue"
```

This applies to all strings that will be displayed to users, including:
- Button titles
- Labels
- Alert messages
- Navigation titles
- Placeholder text
- Error messages

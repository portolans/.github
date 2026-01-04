# iOS Development Best Practices

This document contains best practices for iOS app development using Swift and SwiftUI. Follow these principles when assisting with iOS projects.

---

## Architecture & Project Structure

### Recommended Architecture: MVVM
- Use **Model-View-ViewModel (MVVM)** as the primary architecture pattern for SwiftUI apps
- Keep Views focused solely on rendering UI; move business logic to ViewModels
- Consider **The Composable Architecture (TCA)** for complex apps requiring strict separation and testability
- Avoid "Massive View Controllers" - if using UIKit, break down large controllers

### Project Organization
- Organize by feature/module rather than by file type
- Group related Views, ViewModels, and Models together
- Use Swift Package Manager for modularization in large apps
- Keep a clear separation between UI layer, business logic, and data layer

```
App/
├── Features/
│   ├── Authentication/
│   │   ├── Views/
│   │   ├── ViewModels/
│   │   └── Models/
│   └── Dashboard/
├── Core/
│   ├── Networking/
│   ├── Storage/
│   └── Utilities/
└── Resources/
```

---

## SwiftUI State Management

### Property Wrapper Selection (iOS 17+)

| Wrapper | Use Case |
|---------|----------|
| `@State` | Local view state, simple value types, or `@Observable` class instances |
| `@Binding` | Two-way connection to state owned by a parent view |
| `@Environment` | Dependency injection from the environment |
| `@Bindable` | Create bindings to properties of `@Observable` objects |

### Modern Approach with @Observable
```swift
@Observable
class UserViewModel {
    var username = ""
    var isLoading = false

    func fetchUser() async { ... }
}

struct UserView: View {
    @State private var viewModel = UserViewModel()

    var body: some View {
        // SwiftUI automatically tracks property access
    }
}
```

### Best Practices
- Prefer `@Observable` over `ObservableObject` + `@Published` for new code
- Keep `@State` small - avoid storing large data structures
- Maintain a single source of truth for each piece of data
- Use `.task` instead of `.onAppear` for async work
- Push expensive computations out of view bodies
- Never run network requests directly in view structures

---

## Swift Concurrency

### Async/Await Fundamentals
```swift
func fetchData() async throws -> Data {
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}
```

### MainActor for UI Updates
```swift
@MainActor
class ProfileViewModel: ObservableObject {
    @Published var profile: Profile?

    func loadProfile() async {
        // Safe to update @Published properties here
        profile = await networkService.fetchProfile()
    }
}
```

### Best Practices
- Mark ViewModels and UI-updating code with `@MainActor`
- Use structured concurrency with `Task` and `TaskGroup`
- Avoid blocking async contexts with synchronous operations
- Prefer `async let` for concurrent operations that can run in parallel
- Use actors to protect shared mutable state
- Handle task cancellation appropriately with `Task.checkCancellation()`

### Swift 6 Concurrency
- Enable strict concurrency checking to catch data races at compile time
- Ensure types shared across concurrency boundaries conform to `Sendable`
- Use the `@concurrent` attribute when needed (Swift 6.2+)

---

## Security

### Keychain for Sensitive Data
```swift
// Store sensitive data in Keychain, NEVER in UserDefaults
func storeToken(_ token: String) throws {
    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: "authToken",
        kSecValueData as String: token.data(using: .utf8)!,
        kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlocked
    ]
    SecItemAdd(query as CFDictionary, nil)
}
```

### Security Checklist
- **Never hardcode** API keys, secrets, or credentials in source code
- Store passwords, tokens, and keys in the **Keychain**
- Use **Secure Enclave** for cryptographic operations when available
- Choose appropriate Keychain accessibility levels:
  - `kSecAttrAccessibleWhenUnlocked` - Most secure, available only when unlocked
  - `kSecAttrAccessibleAfterFirstUnlock` - Available after first unlock (background tasks)
- Enable **App Transport Security (ATS)** - use HTTPS for all network requests
- Implement **certificate pinning** for sensitive API communications
- Use **biometric authentication** (Face ID/Touch ID) via LocalAuthentication framework
- Implement short-lived access tokens with refresh token rotation
- Validate and sanitize all user input

---

## Networking

### URLSession Best Practices
```swift
actor NetworkService {
    func fetch<T: Decodable>(_ type: T.Type, from url: URL) async throws -> T {
        let (data, response) = try await URLSession.shared.data(from: url)

        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.invalidResponse
        }

        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

### Best Practices
- Use `async/await` for network calls
- Implement proper error handling with typed errors
- Use `Codable` for JSON serialization/deserialization
- Cache responses appropriately using `URLCache`
- Handle network reachability gracefully
- Implement retry logic with exponential backoff for transient failures

---

## Navigation (iOS 16+)

### NavigationStack
```swift
struct ContentView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            ListView()
                .navigationDestination(for: Item.self) { item in
                    DetailView(item: item)
                }
        }
    }
}
```

### Best Practices
- Use `NavigationStack` instead of deprecated `NavigationView`
- Define routes with enums or identifiable models
- Manage navigation state programmatically via `NavigationPath`
- Keep navigation logic in ViewModels for complex flows

---

## Testing

### Unit Testing
```swift
final class UserViewModelTests: XCTestCase {
    var sut: UserViewModel!
    var mockService: MockUserService!

    override func setUp() {
        super.setUp()
        mockService = MockUserService()
        sut = UserViewModel(service: mockService)
    }

    func testFetchUserSuccess() async throws {
        mockService.stubUser = User(name: "Test")

        await sut.fetchUser()

        XCTAssertEqual(sut.user?.name, "Test")
    }
}
```

### Testing Best Practices
- Use **dependency injection** to enable testing with mocks
- Test business logic, not implementation details
- Use `async/await` in tests with `async` test methods
- Mark test methods as `throws` to avoid force-unwrapping
- Focus on critical business logic before aiming for high coverage
- Use Swift Testing (new framework) for Swift-only projects with parallel execution
- Keep XCTest for UI tests and performance tests (Swift Testing doesn't support these yet)

### UI Testing
- Set `continueAfterFailure = false` for UI tests
- Use accessibility identifiers for reliable element queries
- Mock network responses to avoid flaky tests
- Test on real devices for accessibility features

---

## Accessibility

### VoiceOver Support
```swift
Image(systemName: "heart.fill")
    .accessibilityLabel("Favorite")
    .accessibilityHint("Double tap to add to favorites")
    .accessibilityAddTraits(.isButton)
```

### Accessibility Checklist
- Add `.accessibilityLabel()` to all interactive elements and images
- Use `.accessibilityHint()` for additional context on actions
- Group related elements with `.accessibilityElement(children: .combine)`
- Hide decorative elements with `.accessibilityHidden(true)`
- Apply correct traits (`.isButton`, `.isHeader`, `.isLink`)
- Support **Dynamic Type** - avoid fixed font sizes
- Use semantic/system colors for proper contrast in all modes
- Test with VoiceOver on real devices

---

## Performance

### Memory Management
- Use `weak` references in closures to avoid retain cycles
- Profile with Instruments regularly
- Use `@State` for view-local data; avoid large objects
- Implement proper image caching and downsampling

### SwiftUI Performance
```swift
// Use lazy containers for large lists
LazyVStack {
    ForEach(items) { item in
        ItemRow(item: item)
    }
}

// Prefer .task for async work
.task {
    await viewModel.loadData()
}
```

### Best Practices
- Use `LazyVStack`, `LazyHStack`, and `LazyVGrid` for large collections
- Avoid complex computations in view body
- Memoize derived/computed state
- Use `.equatable()` modifier when appropriate
- Profile animations at 60fps target

---

## Error Handling

### Typed Errors
```swift
enum AppError: LocalizedError {
    case networkFailure(underlying: Error)
    case invalidData
    case unauthorized

    var errorDescription: String? {
        switch self {
        case .networkFailure: return "Network connection failed"
        case .invalidData: return "Invalid data received"
        case .unauthorized: return "Please log in again"
        }
    }
}
```

### Best Practices
- Define domain-specific error types conforming to `LocalizedError`
- Provide user-friendly error messages
- Log errors with appropriate detail for debugging
- Handle errors at the appropriate level - don't over-catch
- Use `Result` type when callbacks are necessary

---

## Code Style

### Naming Conventions
- Use **camelCase** for variables, functions, and properties
- Use **PascalCase** for types (classes, structs, enums, protocols)
- Prefix protocol names with descriptive terms, not "I" (e.g., `Fetchable`, `DataProviding`)
- Use clear, descriptive names - prioritize clarity over brevity

### Swift Style
- Prefer `let` over `var` when possible
- Use `guard` for early exits
- Leverage Swift's type inference - avoid redundant type annotations
- Use trailing closure syntax for cleaner code
- Prefer value types (structs) over reference types (classes) when appropriate
- Use extensions to organize code by functionality/protocol conformance

---

## Dependencies

### Dependency Management
- Prefer **Swift Package Manager (SPM)** over CocoaPods/Carthage for new projects
- Pin dependency versions for reproducible builds
- Audit dependencies regularly for security vulnerabilities
- Minimize third-party dependencies when standard library or system frameworks suffice

---

## App Store & Distribution

### Pre-submission Checklist
- Test on multiple device sizes and iOS versions
- Verify accessibility compliance
- Complete privacy nutrition labels accurately
- Prepare clear, concise App Store description and screenshots
- Implement proper error handling and crash reporting
- Test in-app purchases in sandbox environment

---

## Quick Reference

### Do
- Use `@Observable` for ViewModels (iOS 17+)
- Store secrets in Keychain
- Mark UI-updating code with `@MainActor`
- Use `NavigationStack` for navigation
- Test with dependency injection
- Support Dynamic Type and VoiceOver

### Don't
- Store sensitive data in UserDefaults
- Block the main thread with synchronous work
- Hardcode API keys in source code
- Ignore accessibility
- Use force unwrapping (`!`) in production code
- Create retain cycles with strong references in closures

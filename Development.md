# Development Guide

Guide for developers who want to contribute to JournalApp or understand its codebase.

## Table of Contents

1. [Getting Started with Development](#getting-started-with-development)
2. [Project Structure](#project-structure)
3. [Architecture Overview](#architecture-overview)
4. [Contributing Guidelines](#contributing-guidelines)
5. [Development Workflow](#development-workflow)
6. [Testing](#testing)
7. [Debugging](#debugging)
8. [Release Process](#release-process)

## Getting Started with Development

### Prerequisites

**Required Software:**
- **Xcode**: 15.0 or later
- **macOS**: 13.0 (Ventura) or later for development
- **Git**: For version control
- **Swift**: 5.9+ (included with Xcode)

**Recommended Tools:**
- **SwiftLint**: For code style consistency
- **GitHub CLI**: For pull request management
- **Fork/SourceTree**: For Git GUI (optional)

### Cloning the Repository

```bash
# Clone the repository
git clone https://github.com/fluhartyml/JournalApp.git
cd JournalApp

# Open in Xcode
open "Journal App.xcodeproj"
```

### Initial Setup

1. **Open Project in Xcode**
   - Double-click `Journal App.xcodeproj`
   - Wait for Xcode to index files

2. **Review Developer Notes**
   - Open `DeveloperNotes.swift`
   - Read canonical documentation
   - Check for current architecture notes

3. **Build the Project**
   - Select "My Mac" as target
   - Press ⌘R to build and run
   - Verify successful build

4. **Review Contributing Guidelines**
   - Read `CONTRIBUTING.md`
   - Understand code standards
   - Review PR process

## Project Structure

### File Organization

```
JournalApp/
├── Journal App.xcodeproj      # Xcode project file
├── DeveloperNotes.swift        # Canonical developer documentation
├── CONTRIBUTING.md             # Contribution guidelines
├── README.md                   # Project overview
├── .github/
│   └── workflows/              # GitHub Actions CI/CD
├── Sources/
│   ├── ContentView_iOS.swift   # iOS-specific UI
│   ├── ContentView_macOS.swift # macOS-specific UI
│   ├── Models/                 # Data models
│   ├── Views/                  # SwiftUI views
│   ├── ViewModels/             # View models (MVVM)
│   ├── Services/               # Business logic
│   └── Utilities/              # Helper functions
├── Resources/
│   ├── Assets.xcassets/        # Images, icons, colors
│   ├── Info.plist              # App configuration
│   └── Localizable.strings     # Localization
└── Tests/
    ├── JournalAppTests/        # Unit tests
    └── JournalAppUITests/      # UI tests
```

### Key Files

**DeveloperNotes.swift**
- Canonical source of truth for development
- Architecture decisions
- Implementation notes
- Known issues and TODOs

**CONTRIBUTING.md**
- How to contribute
- Code style guidelines
- PR submission process
- Issue reporting

**ContentView_iOS.swift**
- iOS-specific user interface
- Touch-optimized controls
- Mobile layout

**ContentView_macOS.swift**
- macOS-specific user interface
- Desktop-optimized layout
- Keyboard shortcuts

## Architecture Overview

### Design Pattern: MVVM

JournalApp uses Model-View-ViewModel (MVVM) architecture:

```
┌─────────────┐
│    View     │ (SwiftUI)
│ (UI Layer)  │
└──────┬──────┘
       │ Binding
┌──────▼──────┐
│  ViewModel  │ (@Observable/@Published)
│(Presentation)│
└──────┬──────┘
       │ Data flow
┌──────▼──────┐
│    Model    │ (Swift Structs/Classes)
│(Data Layer) │
└──────┬──────┘
       │
┌──────▼──────┐
│  Services   │ (Business Logic)
│ (Data Layer)│
└─────────────┘
```

### Core Components

**Models:**
```swift
// Example: JournalEntry model
struct JournalEntry: Identifiable, Codable {
    let id: UUID
    let date: Date
    var content: String
    var createdAt: Date
    var updatedAt: Date
}
```

**ViewModels:**
```swift
// Example: JournalViewModel
@Observable class JournalViewModel {
    var entries: [JournalEntry] = []
    var currentEntry: JournalEntry?
    var searchText: String = ""

    func loadEntries() { }
    func saveEntry(_ entry: JournalEntry) { }
    func deleteEntry(_ entry: JournalEntry) { }
}
```

**Views:**
```swift
// Example: SwiftUI View
struct EntryListView: View {
    @Bindable var viewModel: JournalViewModel

    var body: some View {
        List(viewModel.entries) { entry in
            EntryRow(entry: entry)
        }
    }
}
```

### Platform-Specific Code

**Conditional Compilation:**
```swift
#if os(macOS)
// macOS-specific code
import AppKit
#elseif os(iOS)
// iOS-specific code
import UIKit
#endif
```

**Separate ContentViews:**
- `ContentView_macOS.swift` - Desktop layout, keyboard shortcuts
- `ContentView_iOS.swift` - Mobile layout, touch gestures

### Data Persistence

**Storage Strategy:**
- Individual markdown files per entry
- Files stored in Application Support directory
- File naming: `YYYY-MM-DD.md`
- Auto-save on text change (debounced)

**File Manager Service:**
```swift
class FileStorageService {
    let baseURL: URL

    func save(entry: JournalEntry) throws { }
    func load(date: Date) throws -> JournalEntry? { }
    func delete(date: Date) throws { }
    func listAllEntries() throws -> [Date] { }
}
```

## Contributing Guidelines

### Code Style

**Swift Style Guide:**
- Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Use SwiftLint for consistency
- 4 spaces for indentation (no tabs)
- Maximum line length: 120 characters

**Naming Conventions:**
```swift
// Classes, Structs, Enums: UpperCamelCase
class JournalViewModel { }
struct JournalEntry { }
enum EntryStatus { }

// Functions, Variables: lowerCamelCase
func loadEntries() { }
var currentEntry: JournalEntry?

// Constants: lowerCamelCase
let maxEntryLength = 10000
```

**SwiftUI Best Practices:**
- Extract subviews for clarity
- Use ViewBuilder for complex layouts
- Leverage @Observable for state management
- Prefer composition over inheritance

### Git Workflow

**Branch Naming:**
```bash
feature/add-search-functionality
bugfix/fix-save-crash
hotfix/critical-data-loss
refactor/improve-file-storage
docs/update-readme
```

**Commit Messages:**
```
Add search functionality to entry list

- Implement full-text search
- Add search bar to sidebar
- Highlight search results
- Update tests

Fixes #123
```

**Pull Request Process:**
1. Fork the repository
2. Create feature branch
3. Make changes with tests
4. Update documentation
5. Submit PR with description
6. Address review comments
7. Merge when approved

### Testing Requirements

**Test Coverage:**
- Unit tests for models and services
- UI tests for critical workflows
- Aim for >70% code coverage
- All new features must include tests

**Running Tests:**
```bash
# Command line
xcodebuild test -project "Journal App.xcodeproj" -scheme JournalApp

# In Xcode
⌘U (Run all tests)
⌘⌥U (Run single test)
```

## Development Workflow

### Daily Development

**Typical Workflow:**
1. Pull latest changes: `git pull origin main`
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes and test locally
4. Commit frequently with clear messages
5. Push to fork: `git push origin feature/my-feature`
6. Create pull request when ready

### Running the App

**Debug Build:**
```bash
# In Xcode
⌘R - Build and Run
⌘. - Stop

# Clean build
⌘⇧K - Clean Build Folder
```

**Release Build:**
```bash
# Product > Archive
# Use for App Store or distribution testing
```

### Hot Reload and Previews

**SwiftUI Previews:**
```swift
#Preview {
    EntryListView(viewModel: JournalViewModel())
}
```

**Enable Previews:**
- Canvas visible: ⌥⌘↩
- Refresh preview: ⌥⌘P
- Pin previews for persistence

### Debugging Techniques

**Print Debugging:**
```swift
print("DEBUG: Entry saved with ID: \(entry.id)")
dump(entry) // Pretty-print object
```

**Breakpoints:**
- Click line number gutter to set
- Conditional breakpoints: Right-click > Edit Breakpoint
- Symbolic breakpoints for errors

**Debug Post-Mortems:**
- Located in repository root
- Example: `2025-09-17-journal-app-debug-session.md`
- Document debugging sessions
- Share learnings with team

### Performance Profiling

**Instruments:**
- Profile > Time Profiler (⌘I)
- Check memory leaks
- Analyze CPU usage
- Monitor file I/O

**Performance Checklist:**
- [ ] Lazy loading for large lists
- [ ] Debounced auto-save
- [ ] Efficient search indexing
- [ ] Minimal view updates
- [ ] Asset optimization

## Testing

### Unit Tests

**Example Test:**
```swift
import XCTest
@testable import JournalApp

class JournalEntryTests: XCTestCase {
    func testEntryCreation() {
        let entry = JournalEntry(
            id: UUID(),
            date: Date(),
            content: "Test content"
        )

        XCTAssertNotNil(entry)
        XCTAssertEqual(entry.content, "Test content")
    }

    func testEntrySerialization() throws {
        let entry = JournalEntry(date: Date(), content: "Test")
        let data = try JSONEncoder().encode(entry)
        let decoded = try JSONDecoder().decode(JournalEntry.self, from: data)

        XCTAssertEqual(entry.content, decoded.content)
    }
}
```

### UI Tests

**Example UI Test:**
```swift
import XCTest

class JournalAppUITests: XCTestCase {
    func testCreateNewEntry() {
        let app = XCUIApplication()
        app.launch()

        // Click new entry button
        app.buttons["New Entry"].tap()

        // Type content
        let editor = app.textViews["EntryEditor"]
        editor.tap()
        editor.typeText("Test journal entry")

        // Verify save
        XCTAssertTrue(app.staticTexts["Saved"].exists)
    }
}
```

### Test Data

**Mock Data:**
```swift
extension JournalEntry {
    static var mockEntry: JournalEntry {
        JournalEntry(
            id: UUID(),
            date: Date(),
            content: "Mock content for testing"
        )
    }

    static var mockEntries: [JournalEntry] {
        (0..<10).map { _ in mockEntry }
    }
}
```

## Debugging

### Common Issues

**Build Failures:**
```bash
# Clean derived data
rm -rf ~/Library/Developer/Xcode/DerivedData

# Reset package cache
File > Packages > Reset Package Caches

# Clean and rebuild
⌘⇧K then ⌘B
```

**Runtime Crashes:**
- Check console output
- Review crash logs: `~/Library/Logs/DiagnosticReports/`
- Use breakpoints to isolate
- Consult post-mortem documents

**UI Not Updating:**
- Verify @Published properties
- Check @Observable conformance
- Ensure main thread updates
- Review SwiftUI state management

### Debug Tools

**LLDB Commands:**
```
po variableName           # Print object
expr variableName = value # Modify variable
bt                        # Backtrace
frame variable           # Show local variables
```

**Xcode Debug Menu:**
- View Debugging (pause app, click Debug > View Debugging > Capture View Hierarchy)
- Memory Graph (detect retain cycles)
- Console (⌘⇧Y)

## Release Process

### Version Numbering

**Semantic Versioning:**
- MAJOR.MINOR.PATCH
- 1.0.0 - Initial release
- 1.1.0 - New features
- 1.1.1 - Bug fixes

### Pre-Release Checklist

- [ ] All tests passing
- [ ] No compiler warnings
- [ ] Documentation updated
- [ ] CHANGELOG updated
- [ ] Version number bumped
- [ ] Screenshots updated (if UI changes)
- [ ] Test on clean install
- [ ] Performance profiling done

### Build Process

**Archive Build:**
1. Product > Archive
2. Distribute App > Copy App
3. Test exported build
4. Create GitHub release
5. Upload to App Store (future)

**GitHub Release:**
```bash
# Tag release
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin v1.0.0

# Create release on GitHub
# Upload built .app (or DMG)
# Include release notes
```

## Resources for Developers

### Documentation

- **SwiftUI**: [developer.apple.com/swiftui](https://developer.apple.com/swiftui/)
- **Swift**: [swift.org/documentation](https://swift.org/documentation/)
- **App Architecture**: [developer.apple.com/documentation/swiftui/app-architecture](https://developer.apple.com/documentation/swiftui/app-architecture)

### Repository Resources

- **DeveloperNotes.swift** - Primary developer documentation
- **CONTRIBUTING.md** - Contribution guidelines
- **Post-Mortems/** - Debugging session notes
- **GitHub Issues** - Bug reports and feature requests
- **GitHub Discussions** - Q&A and ideas

### Community

- **GitHub Discussions**: Ask questions, share ideas
- **Issues**: Report bugs, request features
- **Pull Requests**: Contribute code
- **Email**: michael@fluharty.com for direct contact

## Advanced Topics

### Adding New Features

**Feature Development Checklist:**
1. [ ] Create GitHub issue describing feature
2. [ ] Get feedback/approval
3. [ ] Create feature branch
4. [ ] Implement with tests
5. [ ] Update documentation
6. [ ] Submit PR with screenshots/demo
7. [ ] Address review feedback
8. [ ] Merge and close issue

### Localization

**Future Localization Support:**
```swift
// Localizable.strings
"new_entry" = "New Entry";
"save" = "Save";

// In code
Text(NSLocalizedString("new_entry", comment: "New entry button"))
// Or with SwiftUI
Text("new_entry")
```

### Performance Optimization

**Profiling:**
- Use Instruments Time Profiler
- Identify hot paths
- Optimize file I/O
- Lazy load entries
- Cache search results

### Security Considerations

**Data Protection:**
- Use FileProtection for sensitive data
- Implement keychain for credentials (if needed)
- Validate user input
- Sanitize markdown rendering
- Follow OWASP guidelines

## Getting Help

- **Developer Notes**: Read `DeveloperNotes.swift` first
- **GitHub Issues**: Search existing issues
- **Discussions**: Ask in GitHub Discussions
- **Email**: michael@fluharty.com for complex questions
- **Code Review**: Submit draft PRs for early feedback

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

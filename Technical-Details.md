# Technical Details

In-depth technical documentation of JournalApp's architecture, implementation, and design decisions.

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Architecture](#architecture)
3. [Data Model](#data-model)
4. [File System Structure](#file-system-structure)
5. [Performance Considerations](#performance-considerations)
6. [Security and Privacy](#security-and-privacy)
7. [Platform Integration](#platform-integration)
8. [Future Technical Roadmap](#future-technical-roadmap)

## Technology Stack

### Core Technologies

**Language:**
- **Swift 5.9+**: Modern, safe, high-performance language
- 100% Swift codebase
- No Objective-C bridging required
- Swift Concurrency for async operations

**Framework:**
- **SwiftUI**: Declarative UI framework
- Platform-native user experience
- Reactive programming model
- Built-in state management

**Platform:**
- **macOS 12.0+**: Primary target
- **iOS 15.0+**: Planned/partial support
- Apple Silicon and Intel support
- Universal binary

### Dependencies

**System Frameworks:**
```swift
import SwiftUI           // UI framework
import Foundation        // Core functionality
import AppKit           // macOS-specific (macOS)
import UIKit            // iOS-specific (iOS)
import UniformTypeIdentifiers  // File type handling
```

**No External Dependencies:**
- Zero third-party frameworks
- No package manager dependencies
- Minimal attack surface
- Maximum compatibility

### Development Tools

**Build System:**
- Xcode 15.0+
- Swift Package Manager (for future modularization)
- Native build system
- GitHub Actions for CI/CD

**Version Control:**
- Git
- GitHub repository
- Semantic versioning
- Issue tracking

## Architecture

### Design Pattern: MVVM

**Model-View-ViewModel Architecture:**

```
┌──────────────────────────────────────────┐
│              SwiftUI Views               │
│  (ContentView_macOS / ContentView_iOS)   │
└────────────────┬─────────────────────────┘
                 │ @Observable/@Published
                 │ Bindings
┌────────────────▼─────────────────────────┐
│            View Models                   │
│  (JournalViewModel, EditorViewModel)     │
└────────────────┬─────────────────────────┘
                 │ Business Logic
┌────────────────▼─────────────────────────┐
│              Models                      │
│     (JournalEntry, EntryMetadata)        │
└────────────────┬─────────────────────────┘
                 │ Data Operations
┌────────────────▼─────────────────────────┐
│            Services                      │
│  (FileService, SearchService)            │
└────────────────┬─────────────────────────┘
                 │ File I/O
┌────────────────▼─────────────────────────┐
│          File System                     │
│   (Markdown files in Library folder)     │
└──────────────────────────────────────────┘
```

### Component Breakdown

#### Views (SwiftUI)

**Platform-Specific Views:**
```swift
// ContentView_macOS.swift
struct ContentView_macOS: View {
    @Bindable var viewModel: JournalViewModel

    var body: some View {
        NavigationSplitView {
            // Sidebar: Date list, search
            SidebarView(viewModel: viewModel)
        } detail: {
            // Main: Entry editor
            EditorView(viewModel: viewModel)
        }
        .toolbar {
            ToolbarView()
        }
    }
}

// ContentView_iOS.swift
struct ContentView_iOS: View {
    @Bindable var viewModel: JournalViewModel

    var body: some View {
        NavigationStack {
            // Mobile-optimized layout
            EntryListView(viewModel: viewModel)
        }
    }
}
```

**View Components:**
- `SidebarView`: Navigation and date selection
- `EditorView`: Markdown editor with syntax highlighting
- `EntryListView`: List of all entries
- `ToolbarView`: Action buttons and controls
- `PreviewView`: Markdown preview pane

#### ViewModels

**JournalViewModel:**
```swift
@Observable
class JournalViewModel {
    // State
    var entries: [JournalEntry] = []
    var currentEntry: JournalEntry?
    var searchText: String = ""
    var isLoading: Bool = false
    var errorMessage: String?

    // Services
    private let fileService: FileStorageService
    private let searchService: SearchService

    // Operations
    func loadEntries() async { }
    func createEntry(for date: Date) async { }
    func saveEntry(_ entry: JournalEntry) async { }
    func deleteEntry(_ entry: JournalEntry) async { }
    func search(_ query: String) async -> [JournalEntry] { }
}
```

**EditorViewModel:**
```swift
@Observable
class EditorViewModel {
    var text: String = ""
    var isDirty: Bool = false
    var lastSaved: Date?
    var wordCount: Int { text.split(separator: " ").count }

    func autoSave() async { }
    func formatMarkdown(_ style: MarkdownStyle) { }
}
```

#### Models

**JournalEntry:**
```swift
struct JournalEntry: Identifiable, Codable, Hashable {
    let id: UUID
    let date: Date
    var content: String
    var metadata: EntryMetadata
    let createdAt: Date
    var updatedAt: Date

    var fileName: String {
        date.formatted(.iso8601.year().month().day()) + ".md"
    }
}
```

**EntryMetadata:**
```swift
struct EntryMetadata: Codable, Hashable {
    var wordCount: Int
    var tags: [String]
    var mood: String?
    var weather: String?
    var location: String?
    var customFields: [String: String]
}
```

#### Services

**FileStorageService:**
```swift
actor FileStorageService {
    private let baseURL: URL
    private let fileManager: FileManager

    init() {
        // ~/Library/Application Support/JournalApp/Entries/
        baseURL = FileManager.default.urls(
            for: .applicationSupportDirectory,
            in: .userDomainMask
        ).first!.appendingPathComponent("JournalApp/Entries")
    }

    func save(_ entry: JournalEntry) async throws {
        let fileURL = baseURL.appendingPathComponent(entry.fileName)
        let data = entry.content.data(using: .utf8)!
        try data.write(to: fileURL, options: .atomic)
    }

    func load(for date: Date) async throws -> JournalEntry? {
        let fileName = formatDate(date) + ".md"
        let fileURL = baseURL.appendingPathComponent(fileName)
        guard FileManager.default.fileExists(atPath: fileURL.path) else {
            return nil
        }
        let content = try String(contentsOf: fileURL, encoding: .utf8)
        return JournalEntry(date: date, content: content)
    }

    func listAllEntries() async throws -> [Date] {
        let files = try FileManager.default.contentsOfDirectory(at: baseURL)
        return files.compactMap { parseDateFromFileName($0.lastPathComponent) }
    }
}
```

**SearchService:**
```swift
actor SearchService {
    private let fileService: FileStorageService
    private var searchIndex: [String: [Date]] = [:]

    func search(_ query: String) async throws -> [JournalEntry] {
        // Simple full-text search
        let allEntries = try await fileService.listAllEntries()
        var results: [JournalEntry] = []

        for date in allEntries {
            if let entry = try await fileService.load(for: date),
               entry.content.localizedCaseInsensitiveContains(query) {
                results.append(entry)
            }
        }

        return results.sorted { $0.date > $1.date }
    }

    func buildIndex() async throws {
        // Future: Build inverted index for faster search
    }
}
```

## Data Model

### Entry Format

**Markdown File Structure:**
```markdown
# 2025-11-07

## Morning Thoughts

Content goes here...

## Evening Reflection

More content...

---
metadata:
  mood: happy
  tags: [work, productivity]
  wordCount: 234
---
```

**File Naming Convention:**
```
YYYY-MM-DD.md
2025-11-07.md
2025-11-06.md
2025-11-05.md
```

### Data Storage

**Directory Structure:**
```
~/Library/Application Support/JournalApp/
├── Entries/
│   ├── 2025-11-07.md
│   ├── 2025-11-06.md
│   ├── 2025-11-05.md
│   └── ...
├── Preferences/
│   └── settings.json
├── Index/
│   └── search-index.json (future)
└── Backups/
    └── auto-backup-2025-11-07.zip (future)
```

**File Encoding:**
- UTF-8 encoding (mandatory)
- Unix line endings (LF)
- No BOM (Byte Order Mark)
- Plain text markdown

### State Management

**App State:**
```swift
@Observable
class AppState {
    var currentEntry: JournalEntry?
    var selectedDate: Date = Date()
    var viewMode: ViewMode = .editor
    var preferences: UserPreferences
}
```

**User Preferences:**
```swift
struct UserPreferences: Codable {
    var theme: Theme = .system
    var fontSize: CGFloat = 14
    var fontFamily: String = "SF Mono"
    var autoSaveInterval: TimeInterval = 2.0
    var showWordCount: Bool = true
    var enableMarkdownPreview: Bool = true
}
```

## File System Structure

### File Operations

**Read Operation:**
```swift
func loadEntry(for date: Date) async throws -> JournalEntry {
    let fileName = formatFileName(date)
    let fileURL = baseURL.appendingPathComponent(fileName)

    guard FileManager.default.fileExists(atPath: fileURL.path) else {
        throw FileError.notFound
    }

    let content = try String(contentsOf: fileURL, encoding: .utf8)
    return JournalEntry(
        id: UUID(),
        date: date,
        content: content,
        createdAt: fileCreationDate(fileURL),
        updatedAt: fileModificationDate(fileURL)
    )
}
```

**Write Operation:**
```swift
func saveEntry(_ entry: JournalEntry) async throws {
    let fileName = entry.fileName
    let fileURL = baseURL.appendingPathComponent(fileName)

    // Atomic write to prevent corruption
    try entry.content.write(
        to: fileURL,
        atomically: true,
        encoding: .utf8
    )

    // Update metadata
    try setFileTimestamps(fileURL, entry: entry)
}
```

**Delete Operation:**
```swift
func deleteEntry(_ entry: JournalEntry) async throws {
    let fileURL = baseURL.appendingPathComponent(entry.fileName)

    // Move to trash instead of permanent delete
    try FileManager.default.trashItem(at: fileURL, resultingItemURL: nil)
}
```

### Auto-Save Mechanism

**Debounced Auto-Save:**
```swift
class AutoSaveManager {
    private var saveTask: Task<Void, Never>?
    private let debounceInterval: TimeInterval = 2.0

    func scheduleSave(_ entry: JournalEntry) {
        // Cancel previous save task
        saveTask?.cancel()

        // Schedule new save after debounce interval
        saveTask = Task {
            try? await Task.sleep(for: .seconds(debounceInterval))
            guard !Task.isCancelled else { return }
            await saveEntry(entry)
        }
    }
}
```

### File Watching

**Monitor for External Changes:**
```swift
class FileSystemObserver {
    private var dispatchSource: DispatchSourceFileSystemObject?

    func startWatching(url: URL) {
        let descriptor = open(url.path, O_EVTONLY)
        dispatchSource = DispatchSource.makeFileSystemObjectSource(
            fileDescriptor: descriptor,
            eventMask: .write,
            queue: .main
        )

        dispatchSource?.setEventHandler { [weak self] in
            self?.handleFileChange(url)
        }

        dispatchSource?.resume()
    }

    func handleFileChange(_ url: URL) {
        // Reload entry if changed externally
        Task {
            await reloadEntry(from: url)
        }
    }
}
```

## Performance Considerations

### Lazy Loading

**Entry List Virtualization:**
```swift
struct EntryListView: View {
    @Bindable var viewModel: JournalViewModel

    var body: some View {
        List {
            ForEach(viewModel.entries) { entry in
                LazyVStack {
                    EntryRowView(entry: entry)
                }
            }
        }
    }
}
```

### Caching Strategy

**In-Memory Cache:**
```swift
actor EntryCache {
    private var cache: [Date: JournalEntry] = [:]
    private let maxCacheSize = 50

    func get(_ date: Date) -> JournalEntry? {
        cache[date]
    }

    func set(_ entry: JournalEntry) {
        if cache.count >= maxCacheSize {
            evictOldest()
        }
        cache[entry.date] = entry
    }

    private func evictOldest() {
        if let oldest = cache.keys.min() {
            cache.removeValue(forKey: oldest)
        }
    }
}
```

### Search Optimization

**Future: Inverted Index:**
```swift
struct SearchIndex: Codable {
    // Word -> [Dates containing word]
    var index: [String: Set<Date>] = [:]

    mutating func addEntry(_ entry: JournalEntry) {
        let words = entry.content
            .lowercased()
            .components(separatedBy: .whitespacesAndNewlines)

        for word in words where word.count > 2 {
            index[word, default: []].insert(entry.date)
        }
    }

    func search(_ query: String) -> Set<Date> {
        let searchWords = query.lowercased()
            .components(separatedBy: .whitespacesAndNewlines)

        let results = searchWords.compactMap { index[$0] }
        return results.reduce(into: Set<Date>()) { $0.formUnion($1) }
    }
}
```

### Memory Management

**Efficient String Handling:**
```swift
// Avoid copying large strings
func loadEntryContent(_ entry: JournalEntry) -> Substring {
    // Use Substring for zero-copy views
    return entry.content[...]
}

// Release memory when not needed
func clearCache() {
    entries.removeAll(keepingCapacity: false)
}
```

## Security and Privacy

### Local-First Architecture

**No Network Communication:**
- No telemetry or analytics
- No cloud sync (by default)
- No external API calls
- No tracking or data collection
- Completely offline-capable

### Data Protection

**File System Security:**
```swift
// File protection attributes
let attributes: [FileAttributeKey: Any] = [
    .protectionKey: FileProtectionType.complete
]

try FileManager.default.setAttributes(
    attributes,
    ofItemAtPath: fileURL.path
)
```

**Sandboxing:**
- App Sandbox enabled (for Mac App Store)
- Limited file system access
- No network entitlements
- Minimal permissions required

### Privacy by Design

**No Metadata Collection:**
- No usage analytics
- No crash reporting (optional only)
- No user identification
- No device fingerprinting

**GPL v3 License:**
- Open source and auditable
- Transparent implementation
- Community review possible
- No proprietary secrets

## Platform Integration

### macOS Integration

**System Frameworks:**
```swift
#if os(macOS)
import AppKit

// macOS-specific features
class MacOSIntegration {
    // Menu bar integration
    func setupMenuBar() { }

    // Touch Bar support
    func setupTouchBar() { }

    // Services menu
    func registerServices() { }

    // Spotlight integration (future)
    func indexForSpotlight() { }
}
#endif
```

**Keyboard Shortcuts:**
```swift
struct ContentView: View {
    var body: some View {
        view.commands {
            CommandGroup(replacing: .newItem) {
                Button("New Entry") {
                    createNewEntry()
                }
                .keyboardShortcut("n", modifiers: .command)
            }
        }
    }
}
```

### iOS Integration (Planned)

**iOS-Specific Features:**
```swift
#if os(iOS)
import UIKit

// iOS integration
class IOSIntegration {
    // Widget support
    func setupWidgets() { }

    // Shortcuts app integration
    func registerShortcuts() { }

    // Share extension
    func setupShareExtension() { }
}
#endif
```

### Cross-Platform Code

**Conditional Compilation:**
```swift
#if os(macOS)
typealias PlatformColor = NSColor
typealias PlatformFont = NSFont
#elseif os(iOS)
typealias PlatformColor = UIColor
typealias PlatformFont = UIFont
#endif
```

## Future Technical Roadmap

### Planned Features

**Cloud Sync (Optional):**
- CloudKit integration
- End-to-end encryption
- Conflict resolution
- Opt-in only (privacy first)

**Enhanced Search:**
- Full-text search index
- Fuzzy matching
- Tag-based filtering
- Date range queries
- Boolean operators

**Media Support:**
- Image attachments
- Audio recordings
- PDF annotations
- Video links

**Collaboration (Maybe):**
- Shared journals (optional)
- Export to blog platforms
- Publishing workflow
- API for integrations

### Technical Debt

**Areas for Improvement:**
- Add comprehensive unit tests
- Implement UI testing
- Performance profiling
- Memory leak detection
- Code coverage analysis

### Scalability

**Handling Large Journals:**
- Pagination for thousands of entries
- Database backend option (SQLite)
- Archive old entries
- Compression for large files
- Incremental loading

## Developer Resources

### Code Documentation

**In-Code Documentation:**
```swift
/// Loads a journal entry for the specified date
/// - Parameter date: The date of the entry to load
/// - Returns: The journal entry if found, nil otherwise
/// - Throws: FileError if file system operation fails
func loadEntry(for date: Date) async throws -> JournalEntry?
```

**DeveloperNotes.swift:**
- Canonical developer documentation
- Architecture decisions
- Implementation notes
- Known issues and workarounds

### Testing Strategy

**Unit Tests:**
```swift
class JournalEntryTests: XCTestCase {
    func testEntryCreation() {
        let entry = JournalEntry(date: Date(), content: "Test")
        XCTAssertNotNil(entry.id)
        XCTAssertEqual(entry.content, "Test")
    }

    func testFileNameGeneration() {
        let date = Date(timeIntervalSince1970: 1699315200) // 2023-11-07
        let entry = JournalEntry(date: date, content: "Test")
        XCTAssertEqual(entry.fileName, "2023-11-07.md")
    }
}
```

### Build Configuration

**Debug vs Release:**
```swift
#if DEBUG
let enableLogging = true
let enableDebugUI = true
#else
let enableLogging = false
let enableDebugUI = false
#endif
```

## Performance Metrics

### Target Benchmarks

- **Launch Time**: < 1 second
- **Entry Load**: < 100ms
- **Save Operation**: < 50ms
- **Search (100 entries)**: < 200ms
- **Memory Usage**: < 100MB for 1000 entries

### Profiling Tools

- Instruments Time Profiler
- Instruments Allocations
- Xcode Memory Graph
- SwiftUI View Hierarchy Debugger

## Conclusion

JournalApp is built with modern Swift and SwiftUI best practices, emphasizing privacy, performance, and simplicity. The local-first architecture ensures user data remains private while providing a fast, native experience on Apple platforms.

For more technical details, see:
- **DeveloperNotes.swift** in the repository
- **[Development Guide](Development.md)** for contribution info
- **GitHub Repository**: https://github.com/fluhartyml/JournalApp

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

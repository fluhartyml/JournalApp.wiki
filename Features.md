# JournalApp Features

Comprehensive overview of all features available in JournalApp.

## Core Features

### Markdown Support

JournalApp provides full markdown editing capabilities for rich text formatting without leaving plain text.

**Supported Markdown Elements:**
- Headers (H1-H6)
- Bold, italic, and strikethrough text
- Ordered and unordered lists
- Block quotes
- Code blocks and inline code
- Links
- Horizontal rules
- Tables (extended markdown)

**Benefits:**
- Future-proof format (plain text)
- Easy to read in raw form
- Portable to any system
- Version control friendly
- No vendor lock-in

### Daily Entry Organization

**Date-Based Structure:**
- Automatic date detection and organization
- Calendar view for browsing entries
- Quick navigation to today's entry
- Search by date range
- Jump to any date instantly

**Entry Management:**
- One entry per day (recommended workflow)
- Multiple entries per day (optional)
- Automatic timestamping
- Entry templates for consistency
- Quick entry duplication

### Privacy-Focused Design

**Local-First Architecture:**
- All data stored on your Mac
- No cloud sync (by design)
- No analytics or tracking
- No account required
- No internet connection needed

**Data Security:**
- Files stored in user's Library folder
- Standard macOS file permissions
- Encryption support (via FileVault)
- No telemetry or phone-home
- GPL v3 licensed (transparent code)

### Native macOS Experience

**Platform Integration:**
- SwiftUI-based interface
- Native macOS controls and behaviors
- Keyboard shortcuts throughout
- Touch Bar support (on compatible Macs)
- Dark mode support
- System font support

**Performance:**
- Fast launch time
- Instant search results
- Smooth scrolling and editing
- Minimal memory footprint
- Optimized for Apple Silicon

## Writing Features

### Editor Capabilities

**Text Editing:**
- Syntax highlighting for markdown
- Auto-completion for markdown syntax
- Line numbers (optional)
- Word count and character count
- Reading time estimate
- Spell check integration

**Productivity Tools:**
- Auto-save while typing
- Version history (planned)
- Find and replace
- Multiple undo/redo
- Text snippets (planned)
- Templates support (planned)

### Formatting Options

**Visual Aids:**
- Live markdown preview (toggle)
- Split view: editor and preview
- Focus mode (distraction-free)
- Customizable fonts
- Adjustable text size
- Line spacing control

**Custom Styling:**
- Choose editor font
- Set preview theme
- Custom CSS support (planned)
- Export with styling

## Organization Features

### Navigation

**Sidebar:**
- Calendar month view
- List of recent entries
- Favorites/starred entries
- Search results display
- Tag filtering (planned)

**Search:**
- Full-text search across all entries
- Date range filtering
- Tag-based search (planned)
- Smart search suggestions
- Search result highlighting

### Categorization

**Tagging System (Planned):**
- Add multiple tags per entry
- Tag autocomplete
- Tag cloud view
- Filter by tag
- Tag management

**Custom Metadata:**
- Mood tracking (planned)
- Weather recording (planned)
- Location tagging (planned)
- Custom fields (planned)

## Export and Backup

### Export Options

**Supported Formats:**
- Markdown (.md) - native format
- Plain text (.txt)
- Rich text (.rtf)
- PDF export (planned)
- HTML export (planned)

**Export Scopes:**
- Single entry
- Date range
- All entries
- Filtered results
- Tagged entries

### Backup Features

**Data Protection:**
- Automatic local backup (planned)
- Manual backup to chosen location
- Time Machine compatible
- iCloud Drive compatible (user's choice)
- Dropbox/Google Drive compatible

**Data Portability:**
- Export entire journal
- Import from other apps (planned)
- Standard markdown format
- No proprietary formatting
- Human-readable files

## Import Features (Planned)

**Supported Sources:**
- Day One journal exports
- Plain text files
- Markdown files
- Other journaling apps
- CSV data

## Additional Features

### Customization

**Appearance:**
- Light and dark themes
- System appearance matching
- Custom accent colors (planned)
- Font customization
- Layout preferences

**Behavior:**
- Startup behavior options
- Auto-launch on login (optional)
- Default view settings
- Keyboard shortcuts
- Editor preferences

### Accessibility

**macOS Accessibility Support:**
- VoiceOver compatible
- Keyboard navigation
- High contrast mode
- Text scaling
- Reduced motion support

### Future Features (Roadmap)

**Planned Enhancements:**
- iOS companion app
- iCloud sync (optional)
- Image attachments
- Audio recording integration
- Drawing/sketching support
- PDF annotation
- Multiple journals
- Encryption options
- Publishing to blog (export)
- AI-powered insights (optional)

## Platform-Specific Features

### macOS Features

**Native Integration:**
- Menu bar extras
- Keyboard shortcuts (⌘N, ⌘S, ⌘F, etc.)
- Quick Look support for exports
- Spotlight integration (planned)
- Share extensions
- Services menu integration

### iOS Features (Planned)

**Mobile Capabilities:**
- iPhone and iPad support
- Separate optimized UI (ContentView_iOS.swift)
- Touch-optimized controls
- Dark mode support
- Widget support (planned)
- Shortcuts app integration (planned)

## Developer Features

**For Contributors:**
- Well-documented codebase
- DeveloperNotes.swift included
- CONTRIBUTING.md guidelines
- GitHub Actions workflow
- Debug post-mortems
- GPL v3 open source

## Performance Characteristics

**Optimizations:**
- Lazy loading of entries
- Efficient search indexing
- Minimal background processes
- Low memory usage
- Fast file I/O
- Optimized for Apple Silicon

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| New Entry | ⌘N |
| Save | ⌘S (auto-save) |
| Find | ⌘F |
| Bold | ⌘B |
| Italic | ⌘I |
| Preferences | ⌘, |
| Close Window | ⌘W |
| Quit | ⌘Q |

## Comparison with Other Apps

### Advantages

**vs. Day One:**
- Free and open source
- Local-first (no cloud required)
- Standard markdown files
- No subscription

**vs. Bear:**
- Simpler, focused on journaling
- No tags required
- Date-centric organization
- GPL licensed

**vs. Notion/Obsidian:**
- Purpose-built for journaling
- Simpler interface
- Faster for daily entries
- Privacy-focused by design

## Feature Availability

| Feature | Current | Planned |
|---------|---------|---------|
| Markdown editing | ✅ | - |
| macOS support | ✅ | - |
| iOS support | ⚠️ (code exists) | ✅ |
| Auto-save | ✅ | - |
| Search | ⚠️ (basic) | ✅ |
| Tags | ❌ | ✅ |
| Images | ❌ | ✅ |
| iCloud sync | ❌ | ✅ |
| PDF export | ❌ | ✅ |
| Encryption | ❌ | ✅ |

Legend: ✅ Available | ⚠️ Partial | ❌ Not yet available

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

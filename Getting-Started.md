# Getting Started with JournalApp

This guide will help you install, configure, and start using JournalApp for your daily journaling needs.

## System Requirements

### Minimum Requirements
- **Operating System**: macOS 12.0 (Monterey) or later
- **Processor**: Apple Silicon (M1/M2/M3) or Intel
- **Memory**: 4GB RAM
- **Storage**: 50MB for application, additional space for journal entries
- **Display**: Any macOS-compatible display

### Recommended
- macOS 13.0 (Ventura) or later
- Apple Silicon processor for best performance
- 8GB RAM or more
- SSD storage for faster file operations

## Installation

### Option 1: Build from Source (Current Method)

Since JournalApp is in active development and not yet released on the App Store, you'll need to build it from source:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/fluhartyml/JournalApp.git
   cd JournalApp
   ```

2. **Open in Xcode**
   ```bash
   open "Journal App.xcodeproj"
   ```

3. **Build and Run**
   - Select your Mac as the target device
   - Click the Run button (⌘R) or select Product > Run
   - The app will build and launch

4. **Create Archive (Optional)**
   - Select Product > Archive
   - Export the application for distribution
   - Move to Applications folder

### Option 2: Future App Store Distribution

JournalApp is planned for App Store distribution. This documentation will be updated when it becomes available.

## First Launch

### Initial Setup

1. **Launch JournalApp** - Double-click the application or launch from your Applications folder

2. **Grant Permissions** - The app may request:
   - File system access for saving journal entries
   - Notification permissions (for daily writing reminders, if implemented)

3. **Welcome Screen** - On first launch, you'll see a welcome screen introducing the app's features

### Creating Your First Entry

1. **New Entry** - Click the "New Entry" button or press ⌘N
2. **Start Writing** - Begin typing in the editor
3. **Use Markdown** - Format your text using markdown syntax
4. **Auto-Save** - Your entry saves automatically as you type
5. **Date Organization** - Entries are automatically organized by date

## Understanding the Interface

### Main Window Layout

```
┌─────────────────────────────────────────┐
│  Menu Bar (File, Edit, View, Help)     │
├─────────────┬───────────────────────────┤
│             │                           │
│  Sidebar    │    Editor Area           │
│  (Dates)    │    (Current Entry)       │
│             │                           │
│             │                           │
├─────────────┴───────────────────────────┤
│  Status Bar (Word Count, Save Status)   │
└─────────────────────────────────────────┘
```

### Key Components

- **Sidebar**: Browse entries by date
- **Editor Area**: Write and edit your journal entries
- **Toolbar**: Quick access to common functions
- **Status Bar**: Entry information and sync status

## Basic Workflow

### Daily Journaling Routine

1. **Open JournalApp** each morning or evening
2. **Select Today's Date** from the sidebar (auto-selected by default)
3. **Write Your Entry** using the markdown editor
4. **Format as Needed** with markdown syntax
5. **Close the App** - everything saves automatically

### Markdown Basics

JournalApp supports standard markdown formatting:

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*
~~Strikethrough~~

- Bullet point
- Another point

1. Numbered list
2. Second item

> Blockquote for reflection

`inline code`
```

## Configuration

### Preferences

Access preferences via **JournalApp > Preferences** (⌘,):

- **General**: Default view, startup behavior
- **Appearance**: Theme, font size, editor preferences
- **Storage**: Journal file location
- **Privacy**: Data handling preferences
- **Advanced**: Debug options, experimental features

### Customizing Your Experience

1. **Font Selection** - Choose your preferred writing font
2. **Theme** - Light or dark mode (follows system preferences)
3. **Storage Location** - Choose where journal files are saved
4. **Markdown Preview** - Toggle live preview mode

## Data Location

### Default Storage

Journal entries are stored in:
```
~/Library/Application Support/JournalApp/Entries/
```

### File Format

- Entries are saved as individual markdown (.md) files
- Named by date: `YYYY-MM-DD.md`
- Plain text format ensures longevity and portability

## Tips for New Users

1. **Write Daily** - Consistency builds the habit
2. **Use Markdown** - Learn basic formatting to enhance your entries
3. **Backup Regularly** - Export your entries periodically
4. **Be Honest** - Your journal is private and for your eyes only
5. **Experiment** - Try different writing styles and formats

## Next Steps

- Read the [Features](Features.md) guide to learn about all capabilities
- Check out the [User Guide](User-Guide.md) for detailed instructions
- Review [Technical Details](Technical-Details.md) if you're a developer
- Visit [Troubleshooting](Troubleshooting.md) if you encounter issues

## Getting Help

- **Documentation**: Browse this wiki for comprehensive guides
- **Issues**: Report bugs on [GitHub Issues](https://github.com/fluhartyml/JournalApp/issues)
- **Contributing**: See [CONTRIBUTING.md](https://github.com/fluhartyml/JournalApp/blob/main/CONTRIBUTING.md)
- **Developer Notes**: Review [DeveloperNotes.swift](https://github.com/fluhartyml/JournalApp/blob/main/DeveloperNotes.swift)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

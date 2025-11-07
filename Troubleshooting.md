# Troubleshooting Guide

Solutions to common issues and problems with JournalApp.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Launch Problems](#launch-problems)
3. [Entry and Editing Issues](#entry-and-editing-issues)
4. [File and Data Issues](#file-and-data-issues)
5. [Performance Problems](#performance-problems)
6. [Search and Navigation](#search-and-navigation)
7. [Export and Backup Issues](#export-and-backup-issues)
8. [Platform-Specific Issues](#platform-specific-issues)
9. [Getting Additional Help](#getting-additional-help)

## Installation Issues

### Cannot Open JournalApp.xcodeproj

**Problem:** Xcode says project file is corrupted or invalid.

**Solutions:**
1. Ensure you have Xcode 15.0 or later installed
2. Update Xcode to latest version
3. Re-clone the repository:
   ```bash
   rm -rf JournalApp
   git clone https://github.com/fluhartyml/JournalApp.git
   ```
4. Check for macOS compatibility (requires macOS 13.0+)

### Build Fails in Xcode

**Problem:** Project won't build, showing compilation errors.

**Solutions:**
1. Clean build folder: Product > Clean Build Folder (⌘⇧K)
2. Delete derived data:
   ```bash
   rm -rf ~/Library/Developer/Xcode/DerivedData
   ```
3. Reset package cache: File > Packages > Reset Package Caches
4. Ensure you're targeting macOS (select "My Mac" in scheme selector)
5. Check Swift version compatibility (requires Swift 5.9+)

### Code Signing Issues

**Problem:** "Code signing is required for product type 'Application'"

**Solutions:**
1. Select project in navigator
2. Go to Signing & Capabilities tab
3. Select your development team
4. Enable "Automatically manage signing"
5. For testing only: disable code signing in build settings (not recommended)

### Missing Dependencies

**Problem:** Build fails with missing import errors.

**Solutions:**
1. Verify all Swift packages resolved: File > Packages > Resolve Package Versions
2. Update packages: File > Packages > Update to Latest Package Versions
3. Check Package.swift or project dependencies
4. Rebuild project

## Launch Problems

### App Crashes on Launch

**Problem:** JournalApp crashes immediately when opened.

**Solutions:**
1. Check Console.app for crash logs
2. Review crash report in `~/Library/Logs/DiagnosticReports/`
3. Delete app preferences:
   ```bash
   rm -rf ~/Library/Preferences/com.fluhartyml.JournalApp.plist
   ```
4. Reset application state:
   ```bash
   rm -rf ~/Library/Application Support/JournalApp/
   ```
   **Warning:** This deletes all journal entries!
5. Rebuild from source with latest commit

### Permission Denied Errors

**Problem:** "JournalApp does not have permission to access..."

**Solutions:**
1. Grant file access in System Settings > Privacy & Security > Files and Folders
2. Reset permissions:
   ```bash
   tccutil reset All com.fluhartyml.JournalApp
   ```
3. Manually grant access when prompted
4. Check that app is not sandboxed incorrectly
5. Verify target permissions in Xcode project settings

### App Not Appearing in Applications

**Problem:** Compiled app doesn't show up or won't install.

**Solutions:**
1. After building, locate app in DerivedData:
   ```bash
   ~/Library/Developer/Xcode/DerivedData/Journal_App-*/Build/Products/Debug/
   ```
2. Copy to Applications folder manually
3. Build archive: Product > Archive, then export
4. Verify build succeeded (check build log)

### Gatekeeper Blocking App

**Problem:** "JournalApp cannot be opened because it is from an unidentified developer"

**Solutions:**
1. Right-click app, select Open (first time only)
2. Or: System Settings > Privacy & Security > Allow anyway
3. Or: Disable Gatekeeper temporarily (not recommended):
   ```bash
   sudo spctl --master-disable
   ```
4. Proper solution: Sign the app with developer certificate

## Entry and Editing Issues

### Cannot Create New Entry

**Problem:** New entry button doesn't work or crashes.

**Solutions:**
1. Check available disk space (need at least 100MB free)
2. Verify write permissions:
   ```bash
   ls -la ~/Library/Application\ Support/JournalApp/
   ```
3. Check Console.app for error messages
4. Try creating entry for different date
5. Reset app preferences (see Launch Problems section)

### Text Not Saving

**Problem:** Changes to entries don't persist after closing app.

**Solutions:**
1. Verify auto-save is enabled (check status bar)
2. Check file permissions on Entries folder
3. Ensure sufficient disk space
4. Look for file lock issues:
   ```bash
   lsof | grep JournalApp
   ```
5. Try manual save (⌘S) if available
6. Check Console.app for write errors

### Markdown Not Rendering

**Problem:** Markdown syntax not formatting correctly.

**Solutions:**
1. Toggle preview mode (if available)
2. Verify markdown syntax is correct
3. Check for conflicting characters or escaping
4. Some markdown features may not be implemented yet
5. Try basic markdown first (headers, bold, italic)
6. Restart app to refresh renderer

### Can't Edit Old Entries

**Problem:** Previously created entries are read-only.

**Solutions:**
1. Check file permissions:
   ```bash
   chmod 644 ~/Library/Application\ Support/JournalApp/Entries/*.md
   ```
2. Verify files aren't locked in Finder (Get Info > Locked checkbox)
3. Close any other apps that might have files open
4. Try editing in external text editor to verify file access
5. Restore from backup if corrupted

### Text Disappears or Corrupts

**Problem:** Entry content vanishes or shows garbled text.

**Solutions:**
1. Check file encoding (should be UTF-8)
2. Look for corrupted .md files:
   ```bash
   file ~/Library/Application\ Support/JournalApp/Entries/*.md
   ```
3. Restore from Time Machine backup
4. Check for disk errors:
   ```bash
   diskutil verifyVolume /
   ```
5. Report as critical bug with steps to reproduce

## File and Data Issues

### Cannot Find Journal Entries

**Problem:** Previously created entries don't appear in app.

**Solutions:**
1. Verify files exist:
   ```bash
   ls ~/Library/Application\ Support/JournalApp/Entries/
   ```
2. Check date format of files (should be YYYY-MM-DD.md)
3. Verify file permissions (readable by user)
4. Look in alternate locations (check app preferences)
5. Rebuild index (if app has this feature)

### Duplicate Entries Appearing

**Problem:** Same entry shows up multiple times.

**Solutions:**
1. Check for duplicate files with similar names
2. Look for hidden files:
   ```bash
   ls -la ~/Library/Application\ Support/JournalApp/Entries/
   ```
3. Delete duplicates manually
4. Verify date parsing logic
5. Restart app to refresh list

### Missing Data After Update

**Problem:** Entries disappeared after app update.

**Solutions:**
1. Check if data location changed
2. Search for old data:
   ```bash
   find ~/Library -name "*.md" -mtime -30
   ```
3. Restore from Time Machine
4. Check migration logs in Console.app
5. Report as critical bug

### Files Won't Import

**Problem:** Cannot import markdown files from other sources.

**Solutions:**
1. Verify file format (plain text markdown)
2. Check file encoding (UTF-8 required)
3. Rename to correct format: YYYY-MM-DD.md
4. Place manually in Entries folder
5. Restart app to detect new files
6. Import feature may not be implemented yet

### Large Files Causing Issues

**Problem:** Very long entries cause performance problems.

**Solutions:**
1. Split large entries into multiple days
2. Remove unnecessary content
3. Check for embedded binary data
4. Optimize markdown (remove excessive formatting)
5. Report performance issue with file size

## Performance Problems

### App Running Slowly

**Problem:** JournalApp feels sluggish or unresponsive.

**Solutions:**
1. Restart the application
2. Check Activity Monitor for high CPU/memory usage
3. Reduce number of entries (archive old ones)
4. Close other memory-intensive apps
5. Check for background processes:
   ```bash
   ps aux | grep JournalApp
   ```
6. Rebuild from source with optimization flags

### Slow Search

**Problem:** Search takes too long to return results.

**Solutions:**
1. Index may need rebuilding (if feature exists)
2. Reduce search scope (use date filters)
3. Simplify search query
4. Check disk I/O performance
5. Archive old entries to separate location

### High Memory Usage

**Problem:** JournalApp consuming excessive RAM.

**Solutions:**
1. Check for memory leaks in Activity Monitor
2. Restart app periodically
3. Report issue with details:
   - Number of entries
   - Average entry size
   - Memory usage (from Activity Monitor)
4. Close and reopen to free memory
5. Reduce number of loaded entries

### Lag When Typing

**Problem:** Noticeable delay between keypress and text appearing.

**Solutions:**
1. Disable auto-save (if option exists) temporarily
2. Reduce auto-save frequency
3. Check for background file operations
4. Disable markdown preview while typing
5. Verify sufficient system resources available
6. Report as performance bug

## Search and Navigation

### Search Not Finding Entries

**Problem:** Known entries don't appear in search results.

**Solutions:**
1. Verify search syntax (case sensitivity, etc.)
2. Try broader search terms
3. Check if entry date is within search range
4. Rebuild search index (if available)
5. Search directly in files:
   ```bash
   grep -r "search term" ~/Library/Application\ Support/JournalApp/Entries/
   ```

### Calendar Not Showing All Dates

**Problem:** Some entry dates missing from calendar view.

**Solutions:**
1. Check date format of missing entries
2. Verify files are in correct location
3. Refresh calendar view (close and reopen)
4. Look for date parsing errors in console
5. Manually check files for those dates

### Cannot Navigate to Specific Date

**Problem:** Date picker or navigation not working.

**Solutions:**
1. Try alternative navigation method (keyboard, menu)
2. Restart app
3. Check for date range limitations
4. Verify date is valid (not future date if restricted)
5. Use direct file access as workaround

## Export and Backup Issues

### Export Fails

**Problem:** Cannot export entries or backup journal.

**Solutions:**
1. Check available disk space
2. Verify write permissions to destination
3. Try different export location
4. Export smaller sets of entries
5. Check Console.app for error messages
6. Copy files manually:
   ```bash
   cp -r ~/Library/Application\ Support/JournalApp/Entries/ ~/Desktop/Journal_Backup/
   ```

### Exported Files Unreadable

**Problem:** Exported markdown files won't open or display incorrectly.

**Solutions:**
1. Verify file encoding (should be UTF-8)
2. Try different markdown viewer
3. Open in plain text editor first
4. Check for export corruption
5. Re-export with different format
6. Report bug with sample file

### Backup Restoration Not Working

**Problem:** Cannot restore from backup.

**Solutions:**
1. Verify backup file integrity
2. Check backup format matches current version
3. Manually copy files:
   ```bash
   cp -r ~/Desktop/Journal_Backup/*.md ~/Library/Application\ Support/JournalApp/Entries/
   ```
4. Restart app after manual restoration
5. Verify file permissions after restore

### Time Machine Backup Issues

**Problem:** Time Machine not backing up journal entries.

**Solutions:**
1. Verify Time Machine enabled
2. Check that Application Support isn't excluded
3. Manually add to backup:
   - System Settings > Time Machine > Options
   - Remove exclusions if present
4. Force backup:
   ```bash
   tmutil startbackup
   ```
5. Verify backup contents in Time Machine browser

## Platform-Specific Issues

### macOS Ventura/Sonoma Issues

**Problem:** App behaves differently on newer macOS versions.

**Solutions:**
1. Update to latest JournalApp version
2. Check for macOS-specific bugs in GitHub issues
3. Verify Xcode compatibility
4. Rebuild with latest SDK
5. Report version-specific bug

### Apple Silicon (M1/M2/M3) Issues

**Problem:** Performance or compatibility issues on Apple Silicon.

**Solutions:**
1. Verify building for Apple Silicon architecture
2. Don't force Rosetta mode
3. Check Xcode build settings:
   - Build Settings > Architectures > Standard (Apple Silicon, Intel)
4. Rebuild natively for Apple Silicon
5. Report ARM-specific bugs

### Multi-Monitor Issues

**Problem:** Window positioning or display problems with multiple monitors.

**Solutions:**
1. Reset window position
2. Quit app, disconnect extra monitors, relaunch
3. Check Display settings in System Settings
4. Report multi-monitor bug with setup details

### Dark Mode Issues

**Problem:** UI elements not visible in dark mode.

**Solutions:**
1. Toggle appearance: System Settings > Appearance
2. Restart app after appearance change
3. Check for hard-coded colors in UI
4. Report dark mode bug with screenshots
5. Use light mode as workaround

## Getting Additional Help

### Before Reporting a Bug

**Information to Gather:**
1. JournalApp version (About JournalApp)
2. macOS version (About This Mac)
3. Steps to reproduce issue
4. Screenshots or screen recording
5. Console.app logs (filter for JournalApp)
6. Crash reports (if applicable)

### Console Logs

**Viewing Logs:**
1. Open Console.app
2. Filter for "JournalApp"
3. Reproduce issue
4. Save logs: File > Save Selection As...

**Command Line:**
```bash
log show --predicate 'process == "JournalApp"' --last 1h
```

### Crash Reports

**Location:**
```bash
~/Library/Logs/DiagnosticReports/JournalApp*.crash
```

**Viewing:**
```bash
open ~/Library/Logs/DiagnosticReports/
```

### Reporting Bugs

**Where to Report:**
- GitHub Issues: https://github.com/fluhartyml/JournalApp/issues
- Email: michael@fluharty.com

**Bug Report Template:**
```markdown
**Description:**
Brief description of the issue

**Steps to Reproduce:**
1. Step one
2. Step two
3. Issue occurs

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Environment:**
- JournalApp version: 1.0.0
- macOS version: 14.0
- Hardware: MacBook Pro M2

**Logs/Screenshots:**
Attach relevant files
```

### Getting Help

**Resources:**
1. **Wiki**: This troubleshooting guide
2. **GitHub Issues**: Search existing issues
3. **Developer Notes**: `DeveloperNotes.swift` in repo
4. **Email**: michael@fluharty.com
5. **Discussions**: GitHub Discussions for questions

### Emergency Data Recovery

**If All Else Fails:**

1. **Locate Raw Files:**
   ```bash
   cd ~/Library/Application\ Support/JournalApp/Entries/
   ls -la
   ```

2. **Copy to Safe Location:**
   ```bash
   cp -r ~/Library/Application\ Support/JournalApp/Entries/ ~/Desktop/Journal_Emergency_Backup/
   ```

3. **Open Files Directly:**
   - Use any text editor (TextEdit, VS Code, etc.)
   - Files are plain markdown
   - Fully portable and readable

4. **Alternative Markdown Viewers:**
   - Typora
   - MacDown
   - Marked 2
   - Any markdown editor

## Workarounds

### While Waiting for Fixes

**Common Workarounds:**

1. **Manual File Management:**
   - Edit files directly in text editor
   - Organize with Finder
   - Use git for version control

2. **Alternative Tools:**
   - Obsidian for markdown editing
   - VS Code with markdown extensions
   - Bear or Ulysses (can import markdown)

3. **Automation:**
   - Use shell scripts for batch operations
   - AppleScript for workflow automation
   - Keyboard Maestro for shortcuts

4. **Hybrid Approach:**
   - Use JournalApp for browsing
   - Edit in external editor
   - Best of both worlds

## Known Issues

Check the GitHub repository for current known issues:
https://github.com/fluhartyml/JournalApp/issues

**Common Known Issues:**
- Search feature may be basic/limited (planned improvements)
- Image support not yet implemented (on roadmap)
- Tag system not yet available (planned feature)
- iOS version exists but may not be fully functional
- iCloud sync not yet implemented (planned)

## Still Having Issues?

If this guide doesn't resolve your problem:

1. **Search GitHub Issues**: Someone may have reported it
2. **Create New Issue**: Detailed bug report with reproduction steps
3. **Check Developer Notes**: `DeveloperNotes.swift` may have relevant info
4. **Email Developer**: michael@fluharty.com for direct assistance
5. **Fork and Fix**: GPL v3 allows you to fix and contribute back!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

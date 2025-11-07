# JournalApp User Guide

Complete guide to using JournalApp for daily journaling and personal documentation.

## Table of Contents

1. [Daily Journaling Workflow](#daily-journaling-workflow)
2. [Creating and Editing Entries](#creating-and-editing-entries)
3. [Markdown Formatting](#markdown-formatting)
4. [Organizing Your Journal](#organizing-your-journal)
5. [Search and Navigation](#search-and-navigation)
6. [Export and Backup](#export-and-backup)
7. [Tips and Best Practices](#tips-and-best-practices)

## Daily Journaling Workflow

### Morning Journaling

**Recommended Routine:**

1. Launch JournalApp
2. Today's date auto-selected
3. Write morning thoughts:
   - Gratitude list
   - Goals for the day
   - How you're feeling
   - Intentions

**Example Morning Entry:**
```markdown
# Monday, November 7, 2025

## Morning Reflections

**Grateful for:**
- Quiet morning with coffee
- Good night's sleep
- Upcoming project launch

**Today's Goals:**
1. Complete project documentation
2. Exercise for 30 minutes
3. Call mom

**Intention:** Stay focused and present
```

### Evening Journaling

**End-of-Day Reflection:**

1. Open today's entry (or create new)
2. Add evening section
3. Reflect on the day:
   - Accomplishments
   - Challenges
   - Lessons learned
   - Tomorrow's preparation

**Example Evening Entry:**
```markdown
## Evening Reflection

**What went well:**
- Finished documentation ahead of schedule
- Great workout session
- Productive team meeting

**Challenges:**
- Struggled with focus in afternoon
- Missed mom's call - will try tomorrow

**Learned:** Take breaks more regularly

**Tomorrow:** Start with most important task first
```

## Creating and Editing Entries

### Creating a New Entry

**Method 1: Menu**
- File > New Entry (⌘N)

**Method 2: Toolbar**
- Click "New Entry" button

**Method 3: Date Selection**
- Click a date in sidebar calendar
- Entry auto-created if doesn't exist

### Editing Existing Entries

**Opening Entries:**
1. Select date from sidebar
2. Entry loads in editor
3. Start typing to edit
4. Changes save automatically

**Auto-Save:**
- JournalApp saves as you type
- No manual save needed
- Status indicator shows save state
- Changes persist immediately

### Entry Structure

**Recommended Format:**

```markdown
# Date Header (auto-generated)

## Section 1: Morning/Evening/Topic

Content goes here...

## Section 2: Another Topic

More content...

---

### Metadata (optional)
- Mood: 😊
- Weather: ☀️
- Location: Home
```

## Markdown Formatting

### Basic Syntax

**Headers:**
```markdown
# H1 - Main Title
## H2 - Major Section
### H3 - Subsection
#### H4 - Minor Section
```

**Text Formatting:**
```markdown
**Bold text** or __Bold text__
*Italic text* or _Italic text_
~~Strikethrough text~~
`Inline code`
```

**Lists:**
```markdown
Unordered:
- Item 1
- Item 2
  - Nested item

Ordered:
1. First item
2. Second item
3. Third item
```

**Quotes:**
```markdown
> This is a blockquote
> Perfect for reflections or quotes

> "Be yourself; everyone else is already taken."
> — Oscar Wilde
```

### Advanced Markdown

**Links:**
```markdown
[Link text](https://example.com)
[Reference link][ref]

[ref]: https://example.com
```

**Code Blocks:**
```markdown
```language
function example() {
  return "code block";
}
```
```

**Tables:**
```markdown
| Column 1 | Column 2 |
|----------|----------|
| Data 1   | Data 2   |
| Data 3   | Data 4   |
```

**Horizontal Rules:**
```markdown
---
or
***
or
___
```

### Journaling-Specific Markdown

**Mood Tracking:**
```markdown
**Mood:** 😊 Happy | 😐 Neutral | 😔 Sad

**Energy Level:** ⚡⚡⚡⚡⚡ (5/5)
```

**Habit Tracking:**
```markdown
## Daily Habits
- [x] Meditation
- [x] Exercise
- [ ] Reading
- [x] Healthy eating
```

**Rating System:**
```markdown
**Day Rating:** ⭐⭐⭐⭐ (4/5)

**Productivity:** ████████░░ 80%
**Mood:** ██████████ 100%
**Energy:** ██████░░░░ 60%
```

## Organizing Your Journal

### Date-Based Organization

**Calendar Navigation:**
- Month view in sidebar
- Today button for quick access
- Date picker for jumping to specific dates
- Previous/Next navigation arrows

**Date Formats:**
- Display: "Monday, November 7, 2025"
- Filename: `2025-11-07.md`
- Sorting: Chronological (newest first)

### Searching Your Journal

**Full-Text Search:**
1. Press ⌘F to open search
2. Type search term
3. Results highlight in sidebar
4. Click result to jump to entry

**Search Tips:**
- Use quotes for exact phrases: `"important meeting"`
- Search is case-insensitive
- Searches across all entries
- Results show context snippets

**Advanced Search (Planned):**
- Date range filtering
- Tag-based search
- Mood/metadata filtering
- Boolean operators (AND, OR, NOT)

### Templates (Future Feature)

**Common Templates:**

**Daily Journal:**
```markdown
# {DATE}

## Morning
**Mood:**
**Goals:**
1.
2.
3.

## Evening
**Accomplished:**
**Grateful for:**
**Learned:**
```

**Project Log:**
```markdown
# {DATE} - Project: {NAME}

## Progress
-

## Blockers
-

## Next Steps
-
```

## Export and Backup

### Exporting Entries

**Single Entry Export:**
1. Open entry to export
2. File > Export > Current Entry
3. Choose format (Markdown, TXT, RTF)
4. Select save location
5. Click Save

**Bulk Export:**
1. File > Export > All Entries
2. Choose format and options
3. Select destination folder
4. Entries export with date-based names

**Export Formats:**
- **Markdown (.md)** - Native format, preserves all formatting
- **Plain Text (.txt)** - Plain text without markdown syntax
- **Rich Text (.rtf)** - Formatted text for word processors
- **PDF (planned)** - Paginated, print-ready format
- **HTML (planned)** - Web-viewable format

### Backup Strategy

**Manual Backup:**
1. File > Export > Backup Journal
2. Choose backup location
3. Creates timestamped archive
4. Includes all entries and settings

**Automatic Backup (Recommended):**
- Enable Time Machine for your Mac
- Journal files included automatically
- Hourly backups when connected
- Easy restoration if needed

**Cloud Storage Backup:**
- Navigate to journal folder:
  `~/Library/Application Support/JournalApp/Entries/`
- Copy to cloud storage (Dropbox, iCloud Drive, etc.)
- Files sync automatically
- Access from multiple devices (read-only)

### Data Portability

**Accessing Raw Files:**
```bash
# Journal entry location
~/Library/Application Support/JournalApp/Entries/

# Files named by date
2025-11-07.md
2025-11-06.md
2025-11-05.md
```

**Using Outside JournalApp:**
- Open .md files in any text editor
- View in markdown previewer
- Edit with tools like VS Code, Typora
- Version control with git (if desired)

## Tips and Best Practices

### Building a Journaling Habit

**Consistency Tips:**
1. **Set a Regular Time** - Same time each day (morning or evening)
2. **Start Small** - Even 5 minutes counts
3. **Use Prompts** - Keep a list of journaling prompts
4. **Don't Aim for Perfect** - Write freely without editing
5. **Make it Routine** - Pair with existing habit (coffee, bedtime)

**Staying Motivated:**
- Review past entries weekly
- Track streaks (days journaled)
- Celebrate milestones (30 days, 100 entries)
- Notice patterns and growth
- Be kind to yourself on missed days

### Effective Journaling

**What to Write About:**
- Daily events and experiences
- Feelings and emotions
- Goals and progress
- Problems and solutions
- Gratitude and appreciation
- Ideas and inspiration
- Lessons learned
- Relationships and interactions

**Prompts to Overcome Writer's Block:**
- What am I grateful for today?
- What challenged me today?
- What did I learn?
- What am I looking forward to?
- How do I feel right now?
- What went well today?
- What would I do differently?

### Privacy and Security

**Protecting Your Journal:**
1. **Enable FileVault** - Encrypts entire Mac disk
2. **Use Strong Password** - Secure your Mac login
3. **Lock Screen** - Always lock when away
4. **Backup Encryption** - Encrypt Time Machine backups
5. **Cloud Caution** - Be aware of cloud sync implications

**Privacy Best Practices:**
- Keep Mac secure with password
- Don't share journal files
- Consider separate user account for journaling
- Be cautious with screenshot/screen sharing
- Use Touch ID/Face ID if available

### Markdown Best Practices

**Consistency:**
- Choose one heading style (#) and stick with it
- Use consistent date formats
- Maintain similar entry structure
- Keep formatting simple and readable

**Readability:**
- Use headings to organize sections
- Break up long paragraphs
- Use lists for multiple items
- Add blank lines between sections
- Use horizontal rules to separate major sections

### Organization Strategies

**Daily Structure:**
```markdown
# {Date}

## Morning
[Morning thoughts, goals, gratitude]

## Afternoon (optional)
[Midday reflection]

## Evening
[End-of-day review, wins, lessons]

## Notes
[Random thoughts, ideas, reminders]
```

**Weekly Review:**
- Create "Weekly Review" entries every Sunday/Monday
- Summarize the week
- Note patterns and insights
- Plan for upcoming week
- Link to daily entries

**Monthly/Yearly Reviews:**
- End-of-month reflection entry
- Year-end comprehensive review
- Themes and patterns
- Goals progress
- Major events and milestones

### Keyboard Efficiency

**Essential Shortcuts:**
- ⌘N - New entry
- ⌘F - Find/Search
- ⌘B - Bold selection
- ⌘I - Italic selection
- ⌘K - Insert link (planned)
- ⌘[ - Decrease indent
- ⌘] - Increase indent
- ⌘/ - Toggle comment (planned)

**Navigation:**
- ⌘↑ - Jump to top
- ⌘↓ - Jump to bottom
- ⌘← - Beginning of line
- ⌘→ - End of line
- ⌥← - Previous word
- ⌥→ - Next word

### Advanced Usage

**Custom Workflows:**

**Developer Journal:**
```markdown
# {Date} - Dev Log

## Code Changes
- [Repo] Feature: Description
- [Repo] Bug fix: Description

## Learnings
- New technique/pattern learned
- Resource discovered

## Blockers
- Issue description
- Attempted solutions

## Tomorrow
- [ ] Task 1
- [ ] Task 2
```

**Health & Fitness Journal:**
```markdown
# {Date}

## Exercise
**Type:** Cardio / Strength / Yoga
**Duration:** 45 minutes
**Notes:** Felt strong, increased weights

## Nutrition
**Breakfast:**
**Lunch:**
**Dinner:**

## Wellness
**Sleep:** 7.5 hours
**Water:** 8 glasses
**Mood:** 😊
**Energy:** ⚡⚡⚡⚡
```

**Creative Writing Journal:**
```markdown
# {Date}

## Writing Session
**Project:** Novel / Blog / Poetry
**Words Written:** 500
**Time:** 2 hours

## Ideas
- Plot twist idea
- Character development note

## Progress
Current chapter: 5
Total words: 12,500

## Next Session
Continue with dialogue scene
```

## Troubleshooting Common Issues

For technical issues, see the dedicated [Troubleshooting](Troubleshooting.md) guide.

**Common Usage Questions:**

**Q: How do I delete an entry?**
A: Select entry, press Delete or File > Delete Entry. Confirm deletion.

**Q: Can I edit multiple entries at once?**
A: No, edit one entry at a time. Use search to find entries to modify.

**Q: How do I change the entry date?**
A: Rename the file manually in Finder, or copy content to new dated entry.

**Q: Can I add images?**
A: Not yet - planned for future release. Currently text-only.

**Q: How do I print entries?**
A: File > Export as PDF (planned), then print the PDF.

## Getting More Help

- **Technical Issues**: [Troubleshooting Guide](Troubleshooting.md)
- **Feature Details**: [Features Documentation](Features.md)
- **Development Info**: [Technical Details](Technical-Details.md)
- **Bug Reports**: [GitHub Issues](https://github.com/fluhartyml/JournalApp/issues)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----

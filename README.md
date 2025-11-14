# Note Apple Watch

A native Apple Watch note-taking application built with SwiftUI, featuring local data persistence and an intuitive interface optimized for watchOS.

## Overview

Note Apple Watch is a lightweight, efficient note-taking app designed specifically for Apple Watch. It allows users to quickly create, view, and manage notes directly from their wrist with a clean, minimalist interface that follows Apple's Human Interface Guidelines.

## Screenshots

<img src="Screenshot1.png" alt="Main Screen" width="416" height="496">
<img src="Screenshot2.png" alt="Note List" width="416" height="496">
<img src="Screenshot3.png" alt="Detail View" width="416" height="496">
<img src="Screenshot4.png" alt="Settings View" width="416" height="496">
<img src="Screenshot5.png" alt="Credits View" width="416" height="496">

## Features

- **Quick Note Creation**: Add new notes with a simple text field and plus button
- **CRUD Operations**: Full Create, Read, Update, and Delete functionality
- **Local Data Persistence**: All notes are saved locally using JSON encoding and the file system
- **Swipe to Delete**: Remove notes with a simple swipe gesture
- **Detail View**: View full note content with navigation counter
- **Customizable Display**: Adjust the number of lines displayed in the note list (1-4 lines)
- **Settings Panel**: Configure app preferences including line count display
- **Credits Section**: View developer information with randomized illustrations
- **Empty State**: Clean visual feedback when no notes exist
- **Navigation Stack**: Smooth navigation between views
- **AppStorage Integration**: User preferences persist across app launches

## Technologies Used

- **SwiftUI**: Modern declarative UI framework
- **watchOS**: Apple Watch operating system
- **Codable Protocol**: For JSON encoding/decoding
- **FileManager**: Local file system storage
- **AppStorage**: Property wrapper for UserDefaults
- **NavigationStack**: SwiftUI navigation container
- **UUID**: Unique identifier generation

## Requirements

- **Xcode**: 14.0 or later
- **watchOS**: 9.0 or later
- **Swift**: 5.7 or later
- **Apple Watch**: Series 4 or later (recommended)

## Project Structure

```
SwiftUIProject10-NoteAppleWatch/
├── SwiftUIProject10-NoteAppleWatch Watch App/
│   ├── Model/
│   │   └── Note.swift                    # Data model for notes
│   ├── View/
│   │   ├── ContentView.swift             # Main view with note list
│   │   ├── DetailView.swift              # Individual note detail view
│   │   ├── SettingsView.swift            # Settings configuration
│   │   └── CreditsView.swift             # Developer credits
│   ├── Component/
│   │   └── HeaderView.swift              # Reusable header component
│   ├── Assets.xcassets/
│   │   ├── AppIcon.appiconset/           # App icons
│   │   ├── AccentColor.colorset/         # Accent color
│   │   └── Illustration/                 # Developer illustrations
│   └── SwiftUIProject10_NoteAppleWatchApp.swift  # App entry point
└── README.md
```

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/SwiftUIProject10-NoteAppleWatch.git
   ```

2. **Open in Xcode**
   ```bash
   cd SwiftUIProject10-NoteAppleWatch
   open SwiftUIProject10-NoteAppleWatch.xcodeproj
   ```

3. **Select Target**
   - Choose your Apple Watch or Apple Watch Simulator as the run destination

4. **Build and Run**
   - Press `Cmd + R` or click the Run button in Xcode

## Usage

### Creating a Note
1. Launch the app on your Apple Watch
2. Type your note text in the "Add New Note" field
3. Tap the plus (+) button to save the note
4. The note will appear in the list below

### Viewing a Note
1. Tap on any note in the list
2. The detail view displays the full note text
3. View the note counter (total/current) at the bottom
4. Access Settings (gear icon) or Credits (info icon) from this view

### Deleting a Note
1. Swipe left on any note in the list
2. Tap the delete button
3. The note will be removed and changes saved automatically

### Adjusting Settings
1. Open any note detail view
2. Tap the gear icon at the bottom left
3. Use the slider to adjust line count (1-4 lines)
4. Changes apply immediately to the note list view

## Key Components

### ContentView.swift
The main interface containing:
- Text field for new note input
- Add button with validation
- List view of all notes
- Empty state placeholder
- CRUD operations (save, load, delete)
- Local file system persistence

### Note.swift
Data model with:
- `UUID` for unique identification
- `text` property for note content
- `Codable` conformance for JSON serialization
- `Identifiable` conformance for SwiftUI lists

### DetailView.swift
Individual note display with:
- Full note text in scrollable view
- Note counter (current/total)
- Settings access
- Credits access
- Custom header component

### SettingsView.swift
Configuration panel featuring:
- Line count adjustment (1-4 lines)
- Slider control with real-time updates
- AppStorage persistence

### CreditsView.swift
Developer information with:
- Random developer illustration
- Developer name
- Role/title
- Custom header

### HeaderView.swift
Reusable UI component with:
- Optional title display
- Decorative capsule dividers
- Note icon
- Accent color theming

## Data Persistence

The app uses local file system storage with JSON encoding:

- **Storage Location**: App's document directory
- **File Name**: `notes`
- **Format**: JSON array of Note objects
- **Encoding**: JSONEncoder/JSONDecoder
- **Persistence**: Automatic save on create/delete operations
- **Load**: Automatic on app launch

```swift
// Data stored at:
FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
  .appendingPathComponent("notes")
```

## Customization

### Changing Accent Color
1. Navigate to `Assets.xcassets/AccentColor.colorset/`
2. Modify the color values in `Contents.json`

### Adding More Line Options
In `SettingsView.swift`, modify the slider range:
```swift
Slider(value: ..., in: 1...6, step: 1)  // Increase max to 6
```

### Custom Illustrations
1. Add new images to `Assets.xcassets/Illustration/`
2. Update random range in `CreditsView.swift`:
```swift
@State private var randomNumber: Int = Int.random(in: 1..<5)
```

## Architecture Patterns

- **MVVM-like Structure**: Separation of Model, View, and data logic
- **Property Wrappers**: `@State`, `@AppStorage` for reactive UI
- **Declarative UI**: SwiftUI view composition
- **Unidirectional Data Flow**: State-driven UI updates
- **File System Persistence**: JSONEncoder/FileManager integration

## Best Practices Implemented

- Input validation (empty text check)
- Error handling with try-catch blocks
- Async operations on main thread for UI updates
- Fixed size buttons for consistent touch targets
- Accessibility-friendly component structure
- Preview providers for SwiftUI canvas
- Proper spacing and padding for watchOS screens

## Known Limitations

- No iCloud sync (local storage only)
- No note editing functionality (read-only after creation)
- No search or filtering capabilities
- Limited to text-only notes
- No note categories or tags

## Future Enhancements

- [ ] Add note editing capability
- [ ] Implement iCloud sync
- [ ] Add search functionality
- [ ] Support for voice dictation
- [ ] Note categories/folders
- [ ] Dark mode optimization
- [ ] Complications for watch face
- [ ] Share notes via Messages/Mail

## Author

**Yaro Paul**
- Role: Developer
- Created: December 23, 2024

## Acknowledgments

- Built with SwiftUI for watchOS
- Follows Apple's Human Interface Guidelines
- Uses SF Symbols for icons

## License

This project is available for educational purposes. Please check with the author for specific licensing terms.

## Support

For issues, questions, or contributions, please open an issue in the repository.

---

**Note**: This is a learning project demonstrating SwiftUI development for Apple Watch, local data persistence, and CRUD operations in a watchOS environment.

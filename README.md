# freewrite-editor

`freewrite-editor` is a richer editor-focused version of [freewrite](https://www.freewrite.io/): the same quiet Mac writing app, but with markdown/rich text behavior built into the writing surface.

The goal is still minimal: open the app, write, and stay out of your own way. The difference is that this version treats common markdown actions like first-class editor behavior instead of raw text you have to manually manage.

## What's Different

Compared with the original freewrite experience, this version adds:

- A markdown-aware writing surface backed by AppKit `NSTextView`.
- Live rendering for headings, bold, italic, quotes, lists, dividers, and inline photos.
- Slash commands for quick block changes:
  - `Heading 1`
  - `Heading 2`
  - `Heading 3`
  - `Bullet List`
  - `Numbered List`
  - `Quote`
  - `Divider`
  - `Photo`
  - `Todo`
- Keyboard navigation in the slash menu with Up, Down, Enter, and Escape.
- Inline photo insertion, paste support, rendering, and deletion behavior.
- Automatic markdown list behavior:
  - `*` starts a rounded bullet list.
  - `-` keeps the dash marker.
  - ordered lists renumber when items are inserted.
  - todo items continue as todo items.
- Cleaner markdown deletion behavior for bold text and images.
- Date/time based markdown filenames.
- Hidden scrollbars with normal scrolling.

The app still stores entries as plain `.md` files, so your writing stays portable.

## Requirements

- macOS
- Xcode
- A Mac that can build SwiftUI/AppKit apps

## Run Locally

Clone the repo:

```zsh
git clone https://github.com/itspmenon/freewrite-editor.git
cd freewrite-editor
```

Open the Xcode project:

```zsh
open freewrite.xcodeproj
```

Then in Xcode:

1. Select the `freewrite` scheme.
2. Choose `My Mac` as the run destination.
3. Press `Cmd + R`.

You can also build from the terminal:

```zsh
xcodebuild -project freewrite.xcodeproj -scheme freewrite -configuration Debug build
```

## Use With Codex

You can use Codex to download, run, and customize your own version.

One simple prompt:

```text
Clone https://github.com/itspmenon/freewrite-editor, inspect the project, build it with xcodebuild, and tell me how to run it in Xcode.
```

To make your own version:

```text
Clone https://github.com/itspmenon/freewrite-editor into a new folder called my-writing-app. Then help me rename the app, update the bundle identifier, and change the editor behavior I describe.
```

For feature work, describe the writing behavior you want in plain English:

```text
I want the slash menu to include a code block command. Keep the UI minimal, update the markdown editor behavior, and run the Xcode build when finished.
```

Codex is especially useful here because editor behavior is full of small edge cases: selection, cursor position, markdown syntax, undo grouping, save/reload fidelity, and keyboard shortcuts.

## Project Notes

The editor-specific files are:

- `freewrite/MarkdownTextView.swift`
- `freewrite/MarkdownTextStorage.swift`
- `freewrite/MarkdownEditingEngine.swift`
- `freewrite/SlashCommandMenu.swift`

The main app shell still lives in:

- `freewrite/ContentView.swift`
- `freewrite/freewriteApp.swift`

## Philosophy

This is not trying to become all of Notion. The idea is a quieter thing: a fast, local, markdown-backed writing app with just enough rich editor behavior that writing feels natural.

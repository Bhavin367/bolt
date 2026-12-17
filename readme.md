# Bolt

A lightweight terminal text editor built from scratch in C++. The goal: usable out of the box, without hours of Vim or Neovim configuration.

## Features
- Modal editing with basic Vim-style motions
- Command mode backed by an extensible command registry
- `Ctrl+S` to save from insert mode, for users new to modal editors
- Auto-closing brackets and parentheses
- Protection against switching files with unsaved changes

## Build and run
```bash
mkdir -p build
cd build
cmake ..    # first time only
make && ./bolt
```

## Project structure
The code is split into modules for the editor, rendering, terminal handling, file I/O, commands and utilities. Further notes are in `Docs/`.

## Roadmap
- Visual mode with copy, paste and delete (in progress)
- More motions (next word, delete word, change word)
- Syntax highlighting
- File tree sidebar

## Acknowledgements
The [kilo](https://github.com/antirez/kilo) editor was a reference for the basics. Bolt uses its own architecture.

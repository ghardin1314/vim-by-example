# Vim By Example - Progressive Learning Path

A hands-on approach to mastering Vim through practical exercises. Each lesson builds upon the previous ones, introducing new concepts gradually.

## How to Use This Repository

1. Open each lesson file in Vim: `vim lessons/01-basic-movement.txt`
2. Follow the instructions within each file
3. Practice the commands multiple times until they become muscle memory
4. Move to the next lesson only when comfortable with the current one

## Lesson Plan

### Foundation (Lessons 1-5)
**Goal:** Build muscle memory for basic navigation and editing

#### Lesson 01: Basic Movement
- `h`, `j`, `k`, `l` - character movement
- `w`, `b`, `e` - word movement
- `0`, `^`, `$` - line navigation
- `gg`, `G` - file navigation

#### Lesson 02: Entering and Exiting Vim
- Opening files
- `:w` - saving
- `:q` - quitting
- `:wq` or `ZZ` - save and quit
- `:q!` - force quit without saving

#### Lesson 03: Insert Mode Basics
- `i`, `I` - insert before cursor/line
- `a`, `A` - append after cursor/line
- `o`, `O` - open line below/above
- `ESC` - return to normal mode

#### Lesson 04: Deleting Text
- `x` - delete character
- `dw`, `de`, `db` - delete word
- `dd` - delete line
- `d$`, `D` - delete to end of line
- `d0` - delete to beginning of line

#### Lesson 05: Undo and Redo
- `u` - undo
- `CTRL-r` - redo
- `.` - repeat last command

### Intermediate (Lessons 6-10)
**Goal:** Increase editing efficiency

#### Lesson 06: Copy and Paste
- `yy` - yank (copy) line
- `yw` - yank word
- `p`, `P` - paste after/before
- `"*y`, `"*p` - system clipboard

#### Lesson 07: Visual Mode
- `v` - character visual mode
- `V` - line visual mode
- `CTRL-v` - block visual mode
- Operations in visual mode

#### Lesson 08: Search and Replace
- `/pattern` - search forward
- `?pattern` - search backward
- `n`, `N` - next/previous match
- `:%s/old/new/g` - global replace

#### Lesson 09: Text Objects
- `ciw` - change inner word
- `di"` - delete inside quotes
- `da(` - delete around parentheses
- `vi{` - visual select inside braces

#### Lesson 10: Marks and Jumps
- `ma` - set mark 'a'
- `'a` - jump to mark 'a'
- `CTRL-o`, `CTRL-i` - jump back/forward
- `:marks` - list all marks

### Advanced (Lessons 11-15)
**Goal:** Master powerful Vim features

#### Lesson 11: Macros
- `qa` - record macro to register 'a'
- `q` - stop recording
- `@a` - play macro 'a'
- `@@` - repeat last macro

#### Lesson 12: Buffers and Windows
- `:e filename` - edit file
- `:bn`, `:bp` - next/previous buffer
- `:sp`, `:vsp` - split windows
- `CTRL-w` commands for window navigation

#### Lesson 13: Advanced Movement
- `f`, `F`, `t`, `T` - find/till character
- `%` - matching bracket
- `*`, `#` - search word under cursor
- `{`, `}` - paragraph movement

#### Lesson 14: Registers
- `"ay` - yank to register 'a'
- `"ap` - paste from register 'a'
- `:reg` - view all registers
- `"0` through `"9` - numbered registers

#### Lesson 15: Command-Line Mode
- `:!command` - shell command
- `:r filename` - read file
- `:earlier`, `:later` - time-based undo
- `:set` options

## Practice Tips

1. **Disable arrow keys** in your vimrc to force using hjkl
2. **Start slow** - accuracy before speed
3. **Daily practice** - 15 minutes daily is better than 2 hours weekly
4. **Use Vim for real tasks** - edit actual files you need to work with
5. **Learn one thing at a time** - don't overwhelm yourself

## Vim Configuration

Create a minimal `.vimrc` for learning:

```vim
set number          " Show line numbers
set relativenumber  " Show relative line numbers
set showcmd        " Show partial commands
set ignorecase     " Case insensitive search
set smartcase      " Case sensitive when uppercase present
set incsearch      " Show search matches as you type
set hlsearch       " Highlight search results
syntax on          " Syntax highlighting
```

## Additional Resources

- `:help` - Vim's built-in help system
- `:vimtutor` - Interactive Vim tutorial
- Practice with `vim adventures` or similar games
- Join r/vim community for tips and tricks

## Progress Tracking

Create a `progress.md` file to track your learning:
- [ ] Completed Lesson 01
- [ ] Completed Lesson 02
- [ ] ... (continue for all lessons)
- [ ] Can navigate without thinking
- [ ] Can edit text efficiently
- [ ] Comfortable with visual mode
- [ ] Can use search/replace effectively
- [ ] Understand text objects
- [ ] Can record and use macros
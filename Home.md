 # Welcome to the Al-AsrVim wiki!

# Al-‘Asr_vim

Vim documentation for help

## Features

Can be used as vs-code alternative

- Packer
- LSP
- Syntax Highlight
- Formatting
- Customization

### Quick Help

---

- `:options` for All vim Document

---

## **Commands**

- **Flutter-Tools**
    - `:Flttool` show all Flutter Tools commands in Telescope
    - `:FltFvm` Show all FVM Flutter SDK

# Keybindings

Default keybinding file located in `/lua/root/keymaps.lua` [here](https://github.com/Monzim/Al-AsrVim/blob/main/lua/root/keymaps.lua) you can add your own keybindings. Or you can create your config file in `/lua/<YOUR NAME>/keymaps.lua` and add this path to the `init.lua` file.

 **KEYBINDING ALSO SET IN PLUGIN LEVEL CONFIG FILES 🙂**

---

### Default Leader key **`SPACE`**

`jk` or `ESC` for getting out from **insert mode**

`:` go to **command mode**

`Ctrl + space` code suggestion

`gd` go-to **code definition**

`gr` go-to **code reference**

`Ctrl + \` **toggle terminal**

**FZF**

`Ctrl + p` **find files** FZF

`Leader + sh` **Files History** FZF

`Ctrl + m` **Open Marks** 

**Telescope**

`Leader + f` Find Files

`Ctrl + t` grep search

`Leader + sj` find Buffers

`Leader + vh` help Tags

`Ctrl + x`  selected open in horizontal split

`Ctrl + v` selected open in vertical split

`Ctrl + t` selected open in a tab 

[here see more keybindings telescope](https://github.com/Monzim/Al-AsrVim/blob/main/lua/root/telescope.lua)

**Comment**

`Leader + c` toggle **comment single line**

`Leader + cl` toggle **comment multiple line**

**Visual Mode**

`,`   `.` **indentation** 

`J` or `Alt + j` move **line down**

`K` or `Alt + k` move **line up**

 ****

**Completion Mode**

`Ctrl + space` open the popup menu

`Ctrl + e`  close the popup menu

`Ctrl + c` close the popup menu and go to the command mode

`Ctrl + j` move up in popup menu

`Ctrl + k` move down in popup menu

`TAB` will select an item in the pop-up menu

- **Buffer**
    
    `Ctrl + l` switch to **next buffer**
    
    `Ctrl + h` switch to the **previous buffer**
    
- **Vertical split and Horizontal Split windows**
    
    `Ctrl + j` switch **down** horizontal window
    
    `Ctrl + k` switch **up** horizontal window
    
    `Ctrl + l` switch **right** vertical window
    
    `Ctrl + h` switch **left** vertical window
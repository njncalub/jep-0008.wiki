Sample `Preferences.sublime-settings` file.

```json
{
    "bold_folder_labels": true,
    "detect_indentation": false,
    "draw_minimap_border": true,
    "draw_white_space": "all",
    "ensure_newline_at_eof_on_save": true,
    "fade_fold_buttons": false,
    "find_selected_text": true,
    "font_size": 9.0,
    "highlight_line": true,
    "ignored_packages": [],
    "line_padding_bottom": 1,
    "line_padding_top": 1,
    "margin": -1,
    "open_files_in_new_window": false,
    "rulers":
    [
        80,
        100
    ],
    "scroll_past_end": true,
    "shift_tab_unindent": true,
    "show_full_path": true,
    "tab_size": 4,
    "translate_tabs_to_spaces": true,
    "trim_automatic_white_space": false,
    "trim_trailing_white_space_on_save": false,
    "word_separators": "./\\()\"'-:,.;<>~!@#$%^&*|+=[]{}`~?"
}
```

Sample `Default (OSX).sublime-keymap`
```json
[
    {
        "keys": ["command+option+shift+w"],
        "command": "close_all"
    },
    {
        "keys": ["command+shift+`"],
        "command": "clone_file"
    },
    {
        "keys": ["command+shift+enter"],
        "command": "toggle_side_bar"
    },
    {
        "keys": ["command+\\", "="],
        "command": "expand_tabs"
    },
    {
        "keys": ["command+\\", "-"],
        "command": "unexpand_tabs"
    },
    {
        "keys": ["option+shift+up"],
        "command": "select_lines",
        "args": {
            "forward": false
        }
    },
    {
        "keys": ["option+shift+down"],
        "command": "select_lines",
        "args": {
            "forward": true
        }
    }
]
```
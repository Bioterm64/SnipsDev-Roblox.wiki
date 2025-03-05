- You can customize the behavior of this plugin by adding an entry `_#settings` to your snippets table.

# Options
## General
- `logging_level: number` The logging level of the plugin.
  - `0` No logging *(not recommended)*
  - `1` Log errors 
  - `2` Log warnings *(recommended) (default)*
  - `3` Log info
  - `4` Log verbose
- `error_logging_level: number` The level of the error when calling `error()`. Read [here](https://create.roblox.com/docs/reference/engine/globals/LuaGlobals#error) for more information.

## Autocomplete
- `case_sensitive: boolean` (default: false) The prefix should be case sensitive. Useful for prefixes with the same name but difference capitalization.
- `always_on_top: boolean` (default: true) The snippet suggestion is always shown on top on other suggestions.
- `reload_snippets: "on_tab" | "on_save" | "default"` The behavior of reloading snippets.
  - `on_tab` Reloads snippets when switching to different editor tabs or on save.
  - `on_save` Reloads snippets on save.
  - `default` Reloads snippets on save or manually enabling the plugin. *(default)*

## Editor
- `auto_save: "always" | "on_exit" | number`
  - `always` Saves your snippets on every change.
  - `on_exit` Saves your snippets when exiting the editor. *(default)*
  - `<number>` Saves your snippets at a specified interval (in minutes) and on exiting the editor.
- You can customize the behavior of this plugin by adding an entry `_#settings` to your snippets table.
> Note: You need to enable snippets for those settings to apply.

# Options
## General
- `logging_level: number` The logging level of the plugin.
  - `0` No logging *(NOT recommended)*
  - `1` Log errors 
  - `2` Log warnings *(recommended) (default)*
  - `3` Log info
  - `4` Log verbose

## Autocomplete
- `case_sensitive: boolean` (default: false) The prefix should be case sensitive. Useful for prefixes with the same name but difference capitalization.
- `always_on_top: boolean` (default: true) The snippet suggestion is always shown on top on other suggestions.
- `reload_snippets: "always" | "on_save" | number` The behavior of reloading snippets.
  - `always` Reloads snippets on every keyboard input when editing a script. *(not recommended especially when you have heavy code)*
  - `on_save` Reloads snippets when saving your snippets. *(default)*
  - `<number>` Reloads snippets on a specified interval (in seconds) and when saving your snippets.

## Editor
- `auto_save: "always" | "on_exit" | number`
  - `always` Saves your snippets on every change.
  - `on_exit` Saves your snippets when closing the editor. *(default)*
  - `<number>` Saves your snippets at a specified interval (in seconds) and when closing the editor.
- `backup_history: number` *(default: 10)* The lenght of history to store. 
  - `-1` for no limit. 
  - `0` for no history *(NOT recommended)*
> Due to frequent errors that can occur when saving your snippets, this was introduced in v1.1.
- `timestamp_format: string` The format string for displaying the time in your history. Read [here](https://create.roblox.com/docs/reference/engine/datatypes/DateTime) for more information. *(default: "YYYY-MM-DD HH:mm:ss.SSS")*
- `timestamp_locale: string` The locale time format for the `timestamp_format`. Read [here](https://create.roblox.com/docs/reference/engine/datatypes/DateTime) for more information. *(default: "en-us")*
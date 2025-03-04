- You can customize the behavior of this plugin by adding an entry `_#settings` to your snippets table.

# Options
## Autocomplete
- `case_sensitive: boolean` (default: false) The prefix should be case sensitive. Useful for prefixes with the same name but difference capitalization.
- `always_on_top: boolean` (default: true) The snippet suggestion is always shown on top on other suggestions.

An example usecase is seperating `constants` from others:
``` lua
-- `Edit Snippets` (ModuleScript)

return {
  ["_#settings"] = {
    case_sensitive = true,
  },

  ['Constant: Owner's Name'] = {
    prefix: "MYNAME",
    body: 'local OWNER_NAME = "Roblox"'
  }, 

  ['Snippet: loop'] = {
    prefix: "doloop",
    body: 
[[
for i, v in pairs(table) do
  print(i, v)
end
]]
  }
}
```

## Configuring Snippets
- `always_save: bool` (default: false) Always save your code in every change.
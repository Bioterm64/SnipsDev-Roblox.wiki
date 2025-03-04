# Snippets Dev (wiki)

### Summary
- This plugin relies on loading a `ModuleScript`. So, any code can be executed inside this ModuleScript like [dynamic services](https://github.com/Bioterm64/SnipsDev-Roblox/wiki/Examples#example-with-services) or a print("Hello World!")
- This `ModuleScript` **must** return a table containing all snippets.
- All snippets **must** contain these fields, all other fields are *optional*.

``` lua
"snippet name (any)" = {
  prefix: string
  body: string,
},
```

### Basic Example
``` lua
-- `Edit Snippets` (ModuleScript)

return {
  ['Snippet: ReplicatedStorage'] = {
    prefix = "g_replicated",
    body = "local ReplicatedStorage = game:GetService("ReplicatedStorage")",
    kind = Enum.CompletionItemKind.Snippet,
    description = "Snippet for ReplicationStorage",
  },
  ['Snippet: ReplicationFirst'] = {
    prefix = "g_replicated",
    body = "local ReplicationFirst = game:GetService("ReplicationFirst")",
    kind = Enum.CompletionItemKind.Snippet,
    description = "Snippet for ReplicationFirst",
  }
}
```

### Additional Information
* Visit [Usage](https://github.com/Bioterm64/SnipsDev-Roblox/wiki/Usage) for documentation on all possible fields inside a snippet body.
* Visit [Settings](https://github.com/Bioterm64/SnipsDev-Roblox/wiki/Settings) for possible plugin settings.
* Visit [Examples](https://github.com/Bioterm64/SnipsDev-Roblox/wiki/Examples) for other examples you can do.
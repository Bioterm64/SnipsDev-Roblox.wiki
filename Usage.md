# Usage
- To use this plugin, click on the `Manage Snippets` button in the plugins tab to open the editor.
- Your snippet body **must** contain these following fields.
```lua
"snippet name" = {
  prefix: string
  body: string
},
```
where as:
- `prefix: string`: The prefix of this snippet.
- `body: string`: The snippet code.

## Optional Fields
- `description: string`: The description of this snippet.
- `kind: (Enum.CompletionItemKind | string)`: The kind of this snippet. (default: `Enum.CompletionItemKind.Snippet`).
- `example: string`: An example on how this snippet should be used. (default: `body`).
- `link: string`: A link to the documentation in creator hub.
> Note: This will only work on links in `https://create.roblox.com/`
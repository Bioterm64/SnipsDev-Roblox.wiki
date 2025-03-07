## Template
``` lua
-- `Edit Snippets` (ModuleScript)

return {
  ["_#settings"] = {
    -- General
    logging_level = 2,
    
    -- Autocomplete Options
    case_sensitive = false,
    always_on_top = true,
    reload_snippets = "default",

    -- Editor Options
    auto_save = "on_exit",
    backup_history = 10,
    timestamp_format = "YYYY-MM-DD HH:mm:ss.SSS",
    timestamp_locale = "en-us",
  },
  ["Item 1"] = {
    prefix = "my_prefix",
    body = "my body",
    description = "my description",
    kind = Enum.CompletionItemKind.Snippet,
    example = "my example",
    link = "https://create.roblox.com/docs",
  },
  ["Item 2"] = {
    prefix = "my_prefix",
    body = "my body",
    description = "my description",
    kind = Enum.CompletionItemKind.Snippet,
    example = "my example",
    link = "https://create.roblox.com/docs",
  }
}
```

## Basic Example
- A basic example of snippets
``` lua
return {
  ['Get the ReplicatedStorage'] = {
    prefix = "g_replicated",
    body = "local ReplicatedStorage = game:GetService("ReplicatedStorage")",
    kind = Enum.CompletionItemKind.Snippet,
    description = "Snippet for ReplicationStorage",
  },
  ['Get the ReplicationFirst'] = {
    prefix = "g_replicated",
    body = "local ReplicationFirst = game:GetService("ReplicationFirst")",
    kind = Enum.CompletionItemKind.Snippet,
    description = "Snippet for ReplicationFirst",
  }
}
```

## Example with services
- This snippet provides all game services that can be accessed by the prefix `:<service>`
``` lua
-- This is free and unencumbered software released into the public domain.
-- Anyone is free to copy, modify, distribute, and perform the work, even for commercial purposes, without asking permission.
-- For more information, please refer to <https://unlicense.org/>

-- Made by @EFiryBoi

local function getAllServices()
  local raw_services = {}
  for _, item in game:GetChildren() do
    pcall(function()
      if item.Name == "Instance" then 
        table.insert(raw_services, item.ClassName) 
        return
      end
      table.insert(raw_services, item.Name)
    end)
  end
  
  local services = {}
  
  for _, item: string in raw_services do
    table.insert(services, (item:gsub("%s+", "")))
  end
  
  return services
end

local allServices = getAllServices()
local snippets = {}

for _, name in allServices do
  snippets["Get Service: "..name] = {
    prefix = ":"..name,
    body = "local "..name.." = game:GetService('"..name.."')",
    description = "Snippet for getting "..name,
    kind = Enum.CompletionItemKind.Snippet,
  }
end

return snippets
```
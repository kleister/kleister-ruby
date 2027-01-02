# Kleister::Forge

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID | [optional][readonly] |
| **name** | **String** |  | [optional] |
| **minecraft** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional][readonly] |
| **updated_at** | **Time** |  | [optional][readonly] |

## Example

```ruby
require 'kleister'

instance = Kleister::Forge.new(
  id: null,
  name: null,
  minecraft: null,
  created_at: null,
  updated_at: null
)
```


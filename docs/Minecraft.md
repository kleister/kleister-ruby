# Kleister::Minecraft

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | A ULID | [optional][readonly] |
| **name** | **String** |  | [optional] |
| **type** | **String** |  | [optional] |
| **created_at** | **Time** |  | [optional][readonly] |
| **updated_at** | **Time** |  | [optional][readonly] |

## Example

```ruby
require 'kleister'

instance = Kleister::Minecraft.new(
  id: null,
  name: null,
  type: null,
  created_at: null,
  updated_at: null
)
```


# Kleister::CreateProfileTokenRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **scope** | **String** |  | [optional] |
| **expires_at** | **Time** |  | [optional] |

## Example

```ruby
require 'kleister'

instance = Kleister::CreateProfileTokenRequest.new(
  name: null,
  scope: null,
  expires_at: null
)
```


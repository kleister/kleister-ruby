# Kleister::ListServiceAccounts200Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total** | **Integer** |  |  |
| **limit** | **Integer** |  |  |
| **offset** | **Integer** |  |  |
| **service_accounts** | [**Array&lt;ServiceAccount&gt;**](ServiceAccount.md) |  |  |

## Example

```ruby
require 'kleister'

instance = Kleister::ListServiceAccounts200Response.new(
  total: null,
  limit: null,
  offset: null,
  service_accounts: null
)
```


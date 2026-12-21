# WinthropClient::CreateAdminContractRequestRawContract

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **uploaded_data** | **File** |  | [optional] |
| **school_id** | **Integer** | The school the PDF is filed under (WINAD-10751). Optional when the coach has a position this season (the coach&#39;s current school is used); required otherwise. Only read when uploaded_data is sent. | [optional] |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::CreateAdminContractRequestRawContract.new(
  uploaded_data: null,
  school_id: null
)
```


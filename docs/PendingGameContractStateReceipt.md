# WinthropClient::PendingGameContractStateReceipt

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **schema_version** | **String** |  |  |
| **raw_contract_id** | **Integer** |  |  |
| **occurrences** | [**Array&lt;PendingGameContractReceiptOccurrence&gt;**](PendingGameContractReceiptOccurrence.md) |  |  |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::PendingGameContractStateReceipt.new(
  schema_version: null,
  raw_contract_id: null,
  occurrences: null
)
```


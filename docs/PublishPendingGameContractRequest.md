# WinthropClient::PublishPendingGameContractRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **raw_contract_id** | **Integer** |  |  |
| **expected_sha256** | **String** |  |  |
| **expected_school_id** | **Integer** | The school the PDF was reviewed for. Optional for now; when sent it is enforced under the RawContract lock. | [optional] |
| **occurrences** | [**Array&lt;PublishPendingGameContractRequestOccurrencesInner&gt;**](PublishPendingGameContractRequestOccurrencesInner.md) |  |  |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::PublishPendingGameContractRequest.new(
  raw_contract_id: null,
  expected_sha256: null,
  expected_school_id: null,
  occurrences: null
)
```


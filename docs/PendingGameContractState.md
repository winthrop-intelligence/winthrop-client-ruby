# WinthropClient::PendingGameContractState

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **raw_contract_id** | **Integer** |  |  |
| **school_id** | **Integer** |  |  |
| **game_intake_state** | **String** |  |  |
| **pending** | **Boolean** |  |  |
| **receipt** | [**PendingGameContractStateReceipt**](PendingGameContractStateReceipt.md) |  |  |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::PendingGameContractState.new(
  raw_contract_id: null,
  school_id: null,
  game_intake_state: null,
  pending: null,
  receipt: null
)
```


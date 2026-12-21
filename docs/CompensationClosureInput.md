# WinthropClient::CompensationClosureInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** | Why the compensation is not available. volunteer and graduate_assistant also add their position type. |  |
| **expected_compensation_id** | **Integer** | Required only for student_employee. ID of the reviewed Compensation. | [optional] |
| **expected_position_id** | **Integer** | Required only for student_employee. ID of the sole reviewed Manager position. | [optional] |
| **expected_note** | **String** | Required only for student_employee. Exact prior requested item note, including whitespace. | [optional] |
| **note** | **String** | Operator note, added to the requested item note and as a sentence of the Compensation comment. Existing text is kept except for student_employee, which requires \&quot;Student employee\&quot; and the three student review fields (forbidden for all other reasons). NUL characters are refused. |  |
| **expected_status** | **String** | The requested item status the caller saw; a mismatch is refused with 409. |  |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::CompensationClosureInput.new(
  reason: null,
  expected_compensation_id: null,
  expected_position_id: null,
  expected_note: null,
  note: Not employed. Joined UMES June 2026.,
  expected_status: null
)
```


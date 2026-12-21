# WinthropClient::IncomeReportAttachFileConflict

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **code** | **String** | Why the attachment was refused. coach_mismatch and year_mismatch - the report is not the one expected; already_attached - it already has a document (a competing or repeated request included); figures_present - it already holds an amount (0 included) or a reporting period. |  |
| **errors** | **Hash&lt;String, Array&lt;String&gt;&gt;** | Keyed by the report attribute in the way (coach_id, year, raw_contract_id, outside_income_cents, reported_period). |  |

## Example

```ruby
require 'winthrop-client-ruby'

instance = WinthropClient::IncomeReportAttachFileConflict.new(
  code: null,
  errors: {&quot;raw_contract_id&quot;:[&quot;the income report already has a document&quot;]}
)
```


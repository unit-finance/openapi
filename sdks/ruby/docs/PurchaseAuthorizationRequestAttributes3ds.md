# UnitFinanceSdk::PurchaseAuthorizationRequestAttributes3ds

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **_3ds_indicator** | **String** | Single-character Visa 3DS transaction-level indicator from the risk data field. | [optional] |
| **cavv_type** | **String** | Cardholder Authentication Verification Value (CAVV) type code. | [optional] |

## Example

```ruby
require 'unit_openapi_ruby_sdk'

instance = UnitFinanceSdk::PurchaseAuthorizationRequestAttributes3ds.new(
  _3ds_indicator: null,
  cavv_type: null
)
```


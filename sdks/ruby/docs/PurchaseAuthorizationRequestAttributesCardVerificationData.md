# UnitFinanceSdk::PurchaseAuthorizationRequestAttributesCardVerificationData

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **verification_method** | **String** | The verification method used, one of: Address, CVV2, AddressAndCVV2. | [optional] |
| **cardholder_verification_method** | **String** | Single-character Visa cardholder verification method code. | [optional] |
| **avs_result** | **String** | Address Verification Service (AVS) result. Single character: A (street matches, zip does not), N (no match), R (retry), U (unable to verify), Y (full match), Z (zip matches, street does not). | [optional] |
| **cvv2_result** | **String** | Card Verification Value 2 (CVV2) result. Single character: M (match), N (no match), P (not performed), S (system error), U (unable to verify). | [optional] |

## Example

```ruby
require 'unit_openapi_ruby_sdk'

instance = UnitFinanceSdk::PurchaseAuthorizationRequestAttributesCardVerificationData.new(
  verification_method: null,
  cardholder_verification_method: null,
  avs_result: null,
  cvv2_result: null
)
```


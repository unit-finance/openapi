# UnitFinanceSdk::AtmAuthorizationRequestAttributes

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **created_at** | **Time** | The date the authorization request was created. |  |
| **amount** | **Integer** | The amount (cents) of the authorization request. |  |
| **status** | **String** | The status of the authorization request. Either Pending, Approved or Declined. |  |
| **partial_approval_allowed** | **Boolean** | Indicates whether the authorization request supports partial amount approval. |  |
| **approved_amount** | **Integer** | The amount (cents) that was approved. Available only when status is Approved. | [optional] |
| **decline_reason** | **String** | The reason the authorization request was declined. One of AccountClosed, CardExceedsAmountLimit, DoNotHonor, InsufficientFunds, InvalidMerchant, ReferToCardIssuer, RestrictedCard, Timeout, TransactionNotPermittedToCardholder. Available only when status is Declined | [optional] |
| **direction** | **String** | The direction in which the funds flow (either Debit or Credit). |  |
| **atm_name** | **String** | The name of the ATM. |  |
| **atm_location** | **String** | The location (city, state, etc.) of the ATM. | [optional] |
| **surcharge** | **Float** | The surcharge fee (cents) for the transaction. |  |
| **international_service_fee** | **Float** | The fee (cents) for international transactions. May be null. | [optional] |
| **card_network** | **String** | The card network used, one of: Visa, Interlink, Accel, Allpoint, Other. | [optional] |
| **tags** | **Hash&lt;String, Object&gt;** | See Tags. | [optional] |
| **currency_conversion** | [**CurrencyConversionType**](CurrencyConversionType.md) | When original currency for transaction is not USD. | [optional] |
| **is_international** | **Boolean** | Indicates whether the transaction is international. | [optional] |
| **outcome** | **String** | What your programmatic integration produced when the request reached a terminal decision. See Understanding authorization decisions. | [optional] |

## Example

```ruby
require 'unit_openapi_ruby_sdk'

instance = UnitFinanceSdk::AtmAuthorizationRequestAttributes.new(
  created_at: null,
  amount: null,
  status: null,
  partial_approval_allowed: null,
  approved_amount: null,
  decline_reason: null,
  direction: null,
  atm_name: null,
  atm_location: null,
  surcharge: null,
  international_service_fee: null,
  card_network: null,
  tags: null,
  currency_conversion: null,
  is_international: null,
  outcome: null
)
```


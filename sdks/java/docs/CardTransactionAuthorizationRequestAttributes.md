

# CardTransactionAuthorizationRequestAttributes


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**createdAt** | **OffsetDateTime** | The date the authorization request was created. |  |
|**amount** | **Integer** | The amount (cents) of the authorization request. |  |
|**status** | **String** | The status of the authorization request. Either Pending, Approved or Declined. |  |
|**partialApprovalAllowed** | **Boolean** | Indicates whether the authorization request supports partial amount approval. |  |
|**approvedAmount** | **Integer** | The amount (cents) that was approved. Available only when status is Approved. |  [optional] |
|**declineReason** | **String** | The reason the authorization request was declined. One of AccountClosed, CardExceedsAmountLimit, DoNotHonor, InsufficientFunds, InvalidMerchant, ReferToCardIssuer, RestrictedCard, Timeout, TransactionNotPermittedToCardholder. Available only when status is Declined |  [optional] |
|**merchant** | [**PurchaseTransactionAttributesMerchant**](PurchaseTransactionAttributesMerchant.md) |  |  [optional] |
|**recurring** | **Boolean** | Indicates whether the authorization is recurring |  |
|**paymentMethod** | **String** | The payment method used, one of: Manual, Swipe, Contactless, ChipAndPin, Stored, Other. |  [optional] |
|**digitalWallet** | **String** | The type of digital wallet used, one of: Google, Apple, Other. |  [optional] |
|**cardVerificationData** | [**PurchaseAuthorizationRequestAttributesCardVerificationData**](PurchaseAuthorizationRequestAttributesCardVerificationData.md) |  |  [optional] |
|**cardNetwork** | **String** | The card network used, one of: Visa, Interlink, Accel, Allpoint, Other. |  [optional] |
|**tags** | **Map&lt;String, Object&gt;** | See Tags. If specified when approving the authorization request. |  [optional] |
|**currencyConversion** | [**CurrencyConversionType**](CurrencyConversionType.md) | When original currency for transaction is not USD. |  [optional] |
|**isInternational** | **Boolean** | Indicates whether the transaction is international. |  [optional] |
|**outcome** | **String** | What your programmatic integration produced when the request reached a terminal decision. See Understanding authorization decisions. |  [optional] |
|**direction** | **String** | The direction of the transaction (Credit or Debit). |  |
|**_3ds** | [**PurchaseAuthorizationRequestAttributes3ds**](PurchaseAuthorizationRequestAttributes3ds.md) |  |  [optional] |
|**device** | [**PurchaseAuthorizationRequestAttributesDevice**](PurchaseAuthorizationRequestAttributesDevice.md) |  |  [optional] |




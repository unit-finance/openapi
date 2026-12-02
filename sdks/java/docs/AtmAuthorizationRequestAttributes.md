

# AtmAuthorizationRequestAttributes


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**createdAt** | **OffsetDateTime** | The date the authorization request was created. |  |
|**amount** | **Integer** | The amount (cents) of the authorization request. |  |
|**status** | **String** | The status of the authorization request. Either Pending, Approved or Declined. |  |
|**partialApprovalAllowed** | **Boolean** | Indicates whether the authorization request supports partial amount approval. |  |
|**approvedAmount** | **Integer** | The amount (cents) that was approved. Available only when status is Approved. |  [optional] |
|**declineReason** | **String** | The reason the authorization request was declined. One of AccountClosed, CardExceedsAmountLimit, DoNotHonor, InsufficientFunds, InvalidMerchant, ReferToCardIssuer, RestrictedCard, Timeout, TransactionNotPermittedToCardholder. Available only when status is Declined |  [optional] |
|**direction** | **String** | The direction in which the funds flow (either Debit or Credit). |  |
|**atmName** | **String** | The name of the ATM. |  |
|**atmLocation** | **String** | The location (city, state, etc.) of the ATM. |  [optional] |
|**surcharge** | **BigDecimal** | The surcharge fee (cents) for the transaction. |  |
|**internationalServiceFee** | **BigDecimal** | The fee (cents) for international transactions. May be null. |  [optional] |
|**cardNetwork** | **String** | The card network used, one of: Visa, Interlink, Accel, Allpoint, Other. |  [optional] |
|**tags** | **Map&lt;String, Object&gt;** | See Tags. |  [optional] |
|**currencyConversion** | [**CurrencyConversionType**](CurrencyConversionType.md) | When original currency for transaction is not USD. |  [optional] |
|**isInternational** | **Boolean** | Indicates whether the transaction is international. |  [optional] |
|**outcome** | **String** | What your programmatic integration produced when the request reached a terminal decision. See Understanding authorization decisions. |  [optional] |




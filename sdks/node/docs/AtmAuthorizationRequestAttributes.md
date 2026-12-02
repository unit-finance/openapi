# AtmAuthorizationRequestAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**createdAt** | **string** | The date the authorization request was created. | [default to undefined]
**amount** | **number** | The amount (cents) of the authorization request. | [default to undefined]
**status** | **string** | The status of the authorization request. Either Pending, Approved or Declined. | [default to undefined]
**partialApprovalAllowed** | **boolean** | Indicates whether the authorization request supports partial amount approval. | [default to undefined]
**approvedAmount** | **number** | The amount (cents) that was approved. Available only when status is Approved. | [optional] [default to undefined]
**declineReason** | **string** | The reason the authorization request was declined. One of AccountClosed, CardExceedsAmountLimit, DoNotHonor, InsufficientFunds, InvalidMerchant, ReferToCardIssuer, RestrictedCard, Timeout, TransactionNotPermittedToCardholder. Available only when status is Declined | [optional] [default to undefined]
**direction** | **string** | The direction in which the funds flow (either Debit or Credit). | [default to undefined]
**atmName** | **string** | The name of the ATM. | [default to undefined]
**atmLocation** | **string** | The location (city, state, etc.) of the ATM. | [optional] [default to undefined]
**surcharge** | **number** | The surcharge fee (cents) for the transaction. | [default to undefined]
**internationalServiceFee** | **number** | The fee (cents) for international transactions. May be null. | [optional] [default to undefined]
**cardNetwork** | **string** | The card network used, one of: Visa, Interlink, Accel, Allpoint, Other. | [optional] [default to undefined]
**tags** | **{ [key: string]: any; }** | See Tags. | [optional] [default to undefined]
**currencyConversion** | [**CurrencyConversionType**](CurrencyConversionType.md) | When original currency for transaction is not USD. | [optional] [default to undefined]
**isInternational** | **boolean** | Indicates whether the transaction is international. | [optional] [default to undefined]
**outcome** | **string** | What your programmatic integration produced when the request reached a terminal decision. See Understanding authorization decisions. | [optional] [default to undefined]

## Example

```typescript
import { AtmAuthorizationRequestAttributes } from '@unit-finance/unit-openapi-node-sdk';

const instance: AtmAuthorizationRequestAttributes = {
    createdAt,
    amount,
    status,
    partialApprovalAllowed,
    approvedAmount,
    declineReason,
    direction,
    atmName,
    atmLocation,
    surcharge,
    internationalServiceFee,
    cardNetwork,
    tags,
    currencyConversion,
    isInternational,
    outcome,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

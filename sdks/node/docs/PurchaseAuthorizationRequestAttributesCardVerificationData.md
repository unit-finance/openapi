# PurchaseAuthorizationRequestAttributesCardVerificationData

Verification data captured at the time of authorization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verificationMethod** | **string** | The verification method used, one of: Address, CVV2, AddressAndCVV2. | [optional] [default to undefined]
**cardholderVerificationMethod** | **string** | Single-character Visa cardholder verification method code. | [optional] [default to undefined]
**avsResult** | **string** | Address Verification Service (AVS) result. Single character: A (street matches, zip does not), N (no match), R (retry), U (unable to verify), Y (full match), Z (zip matches, street does not). | [optional] [default to undefined]
**cvv2Result** | **string** | Card Verification Value 2 (CVV2) result. Single character: M (match), N (no match), P (not performed), S (system error), U (unable to verify). | [optional] [default to undefined]

## Example

```typescript
import { PurchaseAuthorizationRequestAttributesCardVerificationData } from '@unit-finance/unit-openapi-node-sdk';

const instance: PurchaseAuthorizationRequestAttributesCardVerificationData = {
    verificationMethod,
    cardholderVerificationMethod,
    avsResult,
    cvv2Result,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

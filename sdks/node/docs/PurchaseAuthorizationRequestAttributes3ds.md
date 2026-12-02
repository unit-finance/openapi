# PurchaseAuthorizationRequestAttributes3ds

3-D Secure (3DS) data for the transaction.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**_3dsIndicator** | **string** | Single-character Visa 3DS transaction-level indicator from the risk data field. | [optional] [default to undefined]
**cavvType** | **string** | Cardholder Authentication Verification Value (CAVV) type code. | [optional] [default to undefined]

## Example

```typescript
import { PurchaseAuthorizationRequestAttributes3ds } from '@unit-finance/unit-openapi-node-sdk';

const instance: PurchaseAuthorizationRequestAttributes3ds = {
    _3dsIndicator,
    cavvType,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

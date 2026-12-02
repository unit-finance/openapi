# TotalAccruedInterest

The Total Accrued Interest resource represents the sum of accrued interest for a given period. It is the `data` object returned by Get Total Accrued Interest. The resource has no `id`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**id** | **string** |  | [optional] [default to undefined]
**attributes** | [**TotalAccruedInterestAttributes**](TotalAccruedInterestAttributes.md) |  | [default to undefined]

## Example

```typescript
import { TotalAccruedInterest } from '@unit-finance/unit-openapi-node-sdk';

const instance: TotalAccruedInterest = {
    type,
    id,
    attributes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

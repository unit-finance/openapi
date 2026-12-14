# AuthorizedUser

`AuthorizedUser` is a JSON:API resource returned by list and get.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**id** | **string** |  | [default to undefined]
**attributes** | [**AuthorizedUserAttributes**](AuthorizedUserAttributes.md) |  | [default to undefined]
**relationships** | [**AuthorizedUserRelationships**](AuthorizedUserRelationships.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AuthorizedUser } from '@unit-finance/unit-openapi-node-sdk';

const instance: AuthorizedUser = {
    type,
    id,
    attributes,
    relationships,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

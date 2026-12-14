# AuthorizedUserAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fullName** | [**FullNameType**](FullNameType.md) | Full name of the authorized user. | [default to undefined]
**email** | **string** | The authorized user\&#39;s email address. | [default to undefined]
**phone** | [**PhoneType**](PhoneType.md) | The authorized user\&#39;s phone number. This number will be used for One Time Password (OTP) authentication. | [default to undefined]
**createdAt** | **string** | The date the authorized user was created. | [optional] [default to undefined]
**jwtSubject** | **string** | See this section for more information. | [optional] [default to undefined]
**status** | **string** | Status of the authorized user. | [default to undefined]
**evaluationStatus** | **string** | Evaluation status of the authorized user. | [default to undefined]
**evaluationId** | **string** | Identifier of the evaluation. | [optional] [default to undefined]
**alertId** | **string** | Identifier of the alert. | [optional] [default to undefined]
**canConnectWithAuthVendor** | **boolean** | Default is true. When set to false, the authorized user cannot authenticate through exchange networks such as Plaid. See Plaid Exchange for more information. | [default to undefined]

## Example

```typescript
import { AuthorizedUserAttributes } from '@unit-finance/unit-openapi-node-sdk';

const instance: AuthorizedUserAttributes = {
    fullName,
    email,
    phone,
    createdAt,
    jwtSubject,
    status,
    evaluationStatus,
    evaluationId,
    alertId,
    canConnectWithAuthVendor,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

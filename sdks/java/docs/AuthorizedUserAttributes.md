

# AuthorizedUserAttributes


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**fullName** | [**FullNameType**](FullNameType.md) | Full name of the authorized user. |  |
|**email** | **String** | The authorized user&#39;s email address. |  |
|**phone** | [**PhoneType**](PhoneType.md) | The authorized user&#39;s phone number. This number will be used for One Time Password (OTP) authentication. |  |
|**createdAt** | **OffsetDateTime** | The date the authorized user was created. |  [optional] |
|**jwtSubject** | **String** | See this section for more information. |  [optional] |
|**status** | **String** | Status of the authorized user. |  |
|**evaluationStatus** | **String** | Evaluation status of the authorized user. |  |
|**evaluationId** | **String** | Identifier of the evaluation. |  [optional] |
|**alertId** | **String** | Identifier of the alert. |  [optional] |
|**canConnectWithAuthVendor** | **Boolean** | Default is true. When set to false, the authorized user cannot authenticate through exchange networks such as Plaid. See Plaid Exchange for more information. |  |




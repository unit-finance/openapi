# UnitFinanceSdk::AuthorizedUserAttributes

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **full_name** | [**FullNameType**](FullNameType.md) | Full name of the authorized user. |  |
| **email** | **String** | The authorized user&#39;s email address. |  |
| **phone** | [**PhoneType**](PhoneType.md) | The authorized user&#39;s phone number. This number will be used for One Time Password (OTP) authentication. |  |
| **created_at** | **Time** | The date the authorized user was created. | [optional] |
| **jwt_subject** | **String** | See this section for more information. | [optional] |
| **status** | **String** | Status of the authorized user. |  |
| **evaluation_status** | **String** | Evaluation status of the authorized user. |  |
| **evaluation_id** | **String** | Identifier of the evaluation. | [optional] |
| **alert_id** | **String** | Identifier of the alert. | [optional] |
| **can_connect_with_auth_vendor** | **Boolean** | Default is true. When set to false, the authorized user cannot authenticate through exchange networks such as Plaid. See Plaid Exchange for more information. |  |

## Example

```ruby
require 'unit_openapi_ruby_sdk'

instance = UnitFinanceSdk::AuthorizedUserAttributes.new(
  full_name: null,
  email: null,
  phone: null,
  created_at: null,
  jwt_subject: null,
  status: null,
  evaluation_status: null,
  evaluation_id: null,
  alert_id: null,
  can_connect_with_auth_vendor: null
)
```


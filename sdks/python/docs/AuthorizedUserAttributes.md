# AuthorizedUserAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**full_name** | [**FullNameType**](FullNameType.md) | Full name of the authorized user. | 
**email** | **str** | The authorized user&#39;s email address. | 
**phone** | [**PhoneType**](PhoneType.md) | The authorized user&#39;s phone number. This number will be used for One Time Password (OTP) authentication. | 
**created_at** | **datetime** | The date the authorized user was created. | [optional] 
**jwt_subject** | **str** | See this section for more information. | [optional] 
**status** | **str** | Status of the authorized user. | 
**evaluation_status** | **str** | Evaluation status of the authorized user. | 
**evaluation_id** | **str** | Identifier of the evaluation. | [optional] 
**alert_id** | **str** | Identifier of the alert. | [optional] 
**can_connect_with_auth_vendor** | **bool** | Default is true. When set to false, the authorized user cannot authenticate through exchange networks such as Plaid. See Plaid Exchange for more information. | 

## Example

```python
from unit_finance_sdk.models.authorized_user_attributes import AuthorizedUserAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizedUserAttributes from a JSON string
authorized_user_attributes_instance = AuthorizedUserAttributes.from_json(json)
# print the JSON string representation of the object
print(AuthorizedUserAttributes.to_json())

# convert the object into a dict
authorized_user_attributes_dict = authorized_user_attributes_instance.to_dict()
# create an instance of AuthorizedUserAttributes from a dict
authorized_user_attributes_from_dict = AuthorizedUserAttributes.from_dict(authorized_user_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



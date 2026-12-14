# AuthorizedUser

`AuthorizedUser` is a JSON:API resource returned by list and get.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**id** | **str** |  | 
**attributes** | [**AuthorizedUserAttributes**](AuthorizedUserAttributes.md) |  | 
**relationships** | [**AuthorizedUserRelationships**](AuthorizedUserRelationships.md) |  | [optional] 

## Example

```python
from unit_finance_sdk.models.authorized_user import AuthorizedUser

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizedUser from a JSON string
authorized_user_instance = AuthorizedUser.from_json(json)
# print the JSON string representation of the object
print(AuthorizedUser.to_json())

# convert the object into a dict
authorized_user_dict = authorized_user_instance.to_dict()
# create an instance of AuthorizedUser from a dict
authorized_user_from_dict = AuthorizedUser.from_dict(authorized_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



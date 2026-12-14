# AuthorizedUserRelationships


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer** | [**Relationship**](Relationship.md) |  | [optional] 
**org** | [**Relationship**](Relationship.md) |  | [optional] 

## Example

```python
from unit_finance_sdk.models.authorized_user_relationships import AuthorizedUserRelationships

# TODO update the JSON string below
json = "{}"
# create an instance of AuthorizedUserRelationships from a JSON string
authorized_user_relationships_instance = AuthorizedUserRelationships.from_json(json)
# print the JSON string representation of the object
print(AuthorizedUserRelationships.to_json())

# convert the object into a dict
authorized_user_relationships_dict = authorized_user_relationships_instance.to_dict()
# create an instance of AuthorizedUserRelationships from a dict
authorized_user_relationships_from_dict = AuthorizedUserRelationships.from_dict(authorized_user_relationships_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



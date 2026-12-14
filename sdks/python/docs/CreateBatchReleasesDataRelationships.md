# CreateBatchReleasesDataRelationships


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_account** | [**Relationship**](Relationship.md) |  | 
**receiver** | [**Relationship**](Relationship.md) |  | 

## Example

```python
from unit_finance_sdk.models.create_batch_releases_data_relationships import CreateBatchReleasesDataRelationships

# TODO update the JSON string below
json = "{}"
# create an instance of CreateBatchReleasesDataRelationships from a JSON string
create_batch_releases_data_relationships_instance = CreateBatchReleasesDataRelationships.from_json(json)
# print the JSON string representation of the object
print(CreateBatchReleasesDataRelationships.to_json())

# convert the object into a dict
create_batch_releases_data_relationships_dict = create_batch_releases_data_relationships_instance.to_dict()
# create an instance of CreateBatchReleasesDataRelationships from a dict
create_batch_releases_data_relationships_from_dict = CreateBatchReleasesDataRelationships.from_dict(create_batch_releases_data_relationships_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



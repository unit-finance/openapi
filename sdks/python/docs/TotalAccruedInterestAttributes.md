# TotalAccruedInterestAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | The total amount of customer accrued interest (in cents). | 

## Example

```python
from unit_finance_sdk.models.total_accrued_interest_attributes import TotalAccruedInterestAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of TotalAccruedInterestAttributes from a JSON string
total_accrued_interest_attributes_instance = TotalAccruedInterestAttributes.from_json(json)
# print the JSON string representation of the object
print(TotalAccruedInterestAttributes.to_json())

# convert the object into a dict
total_accrued_interest_attributes_dict = total_accrued_interest_attributes_instance.to_dict()
# create an instance of TotalAccruedInterestAttributes from a dict
total_accrued_interest_attributes_from_dict = TotalAccruedInterestAttributes.from_dict(total_accrued_interest_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



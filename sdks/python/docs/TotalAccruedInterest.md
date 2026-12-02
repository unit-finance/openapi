# TotalAccruedInterest

The Total Accrued Interest resource represents the sum of accrued interest for a given period. It is the `data` object returned by Get Total Accrued Interest. The resource has no `id`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | 
**id** | **str** |  | [optional] 
**attributes** | [**TotalAccruedInterestAttributes**](TotalAccruedInterestAttributes.md) |  | 

## Example

```python
from unit_finance_sdk.models.total_accrued_interest import TotalAccruedInterest

# TODO update the JSON string below
json = "{}"
# create an instance of TotalAccruedInterest from a JSON string
total_accrued_interest_instance = TotalAccruedInterest.from_json(json)
# print the JSON string representation of the object
print(TotalAccruedInterest.to_json())

# convert the object into a dict
total_accrued_interest_dict = total_accrued_interest_instance.to_dict()
# create an instance of TotalAccruedInterest from a dict
total_accrued_interest_from_dict = TotalAccruedInterest.from_dict(total_accrued_interest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



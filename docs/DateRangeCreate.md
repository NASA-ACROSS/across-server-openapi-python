# DateRangeCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**begin** | **datetime** |  | 
**end** | **datetime** |  | [optional] 

## Example

```python
from across.sdk.v1.models.date_range_create import DateRangeCreate

# TODO update the JSON string below
json = "{}"
# create an instance of DateRangeCreate from a JSON string
date_range_create_instance = DateRangeCreate.from_json(json)
# print the JSON string representation of the object
print(DateRangeCreate.to_json())

# convert the object into a dict
date_range_create_dict = date_range_create_instance.to_dict()
# create an instance of DateRangeCreate from a dict
date_range_create_from_dict = DateRangeCreate.from_dict(date_range_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



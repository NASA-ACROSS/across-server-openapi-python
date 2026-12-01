# RoleBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**name** | **str** |  | 

## Example

```python
from across.sdk.v1.models.role_base import RoleBase

# TODO update the JSON string below
json = "{}"
# create an instance of RoleBase from a JSON string
role_base_instance = RoleBase.from_json(json)
# print the JSON string representation of the object
print(RoleBase.to_json())

# convert the object into a dict
role_base_dict = role_base_instance.to_dict()
# create an instance of RoleBase from a dict
role_base_from_dict = RoleBase.from_dict(role_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



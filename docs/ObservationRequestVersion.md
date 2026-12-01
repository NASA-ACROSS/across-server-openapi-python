# ObservationRequestVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** |  | 
**created_on** | **datetime** |  | 
**modified_on** | **datetime** |  | 

## Example

```python
from across.sdk.v1.models.observation_request_version import ObservationRequestVersion

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationRequestVersion from a JSON string
observation_request_version_instance = ObservationRequestVersion.from_json(json)
# print the JSON string representation of the object
print(ObservationRequestVersion.to_json())

# convert the object into a dict
observation_request_version_dict = observation_request_version_instance.to_dict()
# create an instance of ObservationRequestVersion from a dict
observation_request_version_from_dict = ObservationRequestVersion.from_dict(observation_request_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# ObservationWindow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**begin** | **datetime** |  | 
**end** | **datetime** |  | [optional] 

## Example

```python
from across.sdk.v1.models.observation_window import ObservationWindow

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationWindow from a JSON string
observation_window_instance = ObservationWindow.from_json(json)
# print the JSON string representation of the object
print(ObservationWindow.to_json())

# convert the object into a dict
observation_window_dict = observation_window_instance.to_dict()
# create an instance of ObservationWindow from a dict
observation_window_from_dict = ObservationWindow.from_dict(observation_window_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



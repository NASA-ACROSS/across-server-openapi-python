# ObservationRequestCreateMany

A Pydantic model class representing bulk observation request creation  Parameters -------------- observation_requests: list[ObservationRequestCreate]     A list of ObservationRequestCreate objects to be added in bulk

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**observation_requests** | [**List[ObservationRequestCreate]**](ObservationRequestCreate.md) |  | 

## Example

```python
from across.sdk.v1.models.observation_request_create_many import ObservationRequestCreateMany

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationRequestCreateMany from a JSON string
observation_request_create_many_instance = ObservationRequestCreateMany.from_json(json)
# print the JSON string representation of the object
print(ObservationRequestCreateMany.to_json())

# convert the object into a dict
observation_request_create_many_dict = observation_request_create_many_instance.to_dict()
# create an instance of ObservationRequestCreateMany from a dict
observation_request_create_many_from_dict = ObservationRequestCreateMany.from_dict(observation_request_create_many_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



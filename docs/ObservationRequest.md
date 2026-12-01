# ObservationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**science_justification** | **str** |  | 
**object_name** | **str** |  | 
**object_coordinates** | [**Coordinate**](Coordinate.md) |  | 
**object_position_error** | **float** |  | [optional] 
**object_brightness** | [**UnitValue**](UnitValue.md) |  | 
**observation_window** | [**ObservationWindow**](ObservationWindow.md) |  | 
**exposure_time** | **float** |  | 
**anonymize** | **bool** |  | 
**is_too** | **bool** |  | 
**instrument_id** | **UUID** |  | 
**instrument_configuration** | **Dict[str, object]** |  | [optional] 
**proper_motion** | [**ProperMotion**](ProperMotion.md) |  | 
**id** | **UUID** |  | 
**parent_id** | **UUID** |  | 
**status** | [**ObservationRequestStatus**](ObservationRequestStatus.md) |  | 
**status_reason** | **str** |  | 
**proposal** | [**ObservingProposal**](ObservingProposal.md) |  | [optional] 
**versions** | [**List[ObservationRequestVersion]**](ObservationRequestVersion.md) |  | [optional] 
**created_on** | **datetime** |  | 
**created_by_id** | **UUID** |  | 
**modified_on** | **datetime** |  | 
**modified_by_id** | **UUID** |  | 
**submitted_by** | **str** |  | 

## Example

```python
from across.sdk.v1.models.observation_request import ObservationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationRequest from a JSON string
observation_request_instance = ObservationRequest.from_json(json)
# print the JSON string representation of the object
print(ObservationRequest.to_json())

# convert the object into a dict
observation_request_dict = observation_request_instance.to_dict()
# create an instance of ObservationRequest from a dict
observation_request_from_dict = ObservationRequest.from_dict(observation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



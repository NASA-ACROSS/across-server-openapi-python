# ObservationRequestUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**science_justification** | **str** |  | [optional] 
**object_name** | **str** |  | [optional] 
**object_coordinates** | [**Coordinate**](Coordinate.md) |  | [optional] 
**object_position_error** | **float** |  | [optional] 
**object_brightness** | [**UnitValue**](UnitValue.md) |  | [optional] 
**observation_window** | [**ObservationWindow1**](ObservationWindow1.md) |  | [optional] 
**exposure_time** | **float** |  | [optional] 
**anonymize** | **bool** |  | [optional] 
**is_too** | **bool** |  | [optional] 
**instrument_id** | **UUID** |  | [optional] 
**instrument_configuration** | **Dict[str, object]** |  | [optional] 
**status** | [**ObservationRequestStatus**](ObservationRequestStatus.md) |  | [optional] 
**status_reason** | **str** |  | [optional] 
**proposal** | [**ObservingProposalCreate**](ObservingProposalCreate.md) |  | [optional] 
**proper_motion** | [**ProperMotion**](ProperMotion.md) |  | [optional] 

## Example

```python
from across.sdk.v1.models.observation_request_update import ObservationRequestUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationRequestUpdate from a JSON string
observation_request_update_instance = ObservationRequestUpdate.from_json(json)
# print the JSON string representation of the object
print(ObservationRequestUpdate.to_json())

# convert the object into a dict
observation_request_update_dict = observation_request_update_instance.to_dict()
# create an instance of ObservationRequestUpdate from a dict
observation_request_update_from_dict = ObservationRequestUpdate.from_dict(observation_request_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



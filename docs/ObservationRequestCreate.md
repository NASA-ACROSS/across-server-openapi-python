# ObservationRequestCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**science_justification** | **str** |  | 
**object_name** | **str** |  | 
**object_coordinates** | [**Coordinate**](Coordinate.md) |  | 
**object_position_error** | **float** |  | [optional] 
**object_brightness** | [**UnitValue**](UnitValue.md) |  | 
**observation_window** | [**DateRangeCreate**](DateRangeCreate.md) |  | 
**exposure_time** | **float** |  | 
**anonymize** | **bool** |  | 
**is_too** | **bool** |  | 
**instrument_id** | **UUID** |  | 
**instrument_configuration** | **Dict[str, object]** |  | [optional] 
**proper_motion** | [**ProperMotion**](ProperMotion.md) |  | 
**proposal** | [**ObservingProposalCreate**](ObservingProposalCreate.md) |  | [optional] 

## Example

```python
from across.sdk.v1.models.observation_request_create import ObservationRequestCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ObservationRequestCreate from a JSON string
observation_request_create_instance = ObservationRequestCreate.from_json(json)
# print the JSON string representation of the object
print(ObservationRequestCreate.to_json())

# convert the object into a dict
observation_request_create_dict = observation_request_create_instance.to_dict()
# create an instance of ObservationRequestCreate from a dict
observation_request_create_from_dict = ObservationRequestCreate.from_dict(observation_request_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PageObservationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_number** | **int** |  | 
**page** | **int** |  | 
**page_limit** | **int** |  | 
**items** | [**List[ObservationRequest]**](ObservationRequest.md) |  | 

## Example

```python
from across.sdk.v1.models.page_observation_request import PageObservationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PageObservationRequest from a JSON string
page_observation_request_instance = PageObservationRequest.from_json(json)
# print the JSON string representation of the object
print(PageObservationRequest.to_json())

# convert the object into a dict
page_observation_request_dict = page_observation_request_instance.to_dict()
# create an instance of PageObservationRequest from a dict
page_observation_request_from_dict = PageObservationRequest.from_dict(page_observation_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



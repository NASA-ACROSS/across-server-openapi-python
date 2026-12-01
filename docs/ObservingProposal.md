# ObservingProposal


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**code** | **str** |  | 
**id** | **UUID** |  | 

## Example

```python
from across.sdk.v1.models.observing_proposal import ObservingProposal

# TODO update the JSON string below
json = "{}"
# create an instance of ObservingProposal from a JSON string
observing_proposal_instance = ObservingProposal.from_json(json)
# print the JSON string representation of the object
print(ObservingProposal.to_json())

# convert the object into a dict
observing_proposal_dict = observing_proposal_instance.to_dict()
# create an instance of ObservingProposal from a dict
observing_proposal_from_dict = ObservingProposal.from_dict(observing_proposal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



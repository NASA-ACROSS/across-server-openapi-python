# ObservingProposalCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**code** | **str** |  | 
**id** | **UUID** |  | [optional] 

## Example

```python
from across.sdk.v1.models.observing_proposal_create import ObservingProposalCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ObservingProposalCreate from a JSON string
observing_proposal_create_instance = ObservingProposalCreate.from_json(json)
# print the JSON string representation of the object
print(ObservingProposalCreate.to_json())

# convert the object into a dict
observing_proposal_create_dict = observing_proposal_create_instance.to_dict()
# create an instance of ObservingProposalCreate from a dict
observing_proposal_create_from_dict = ObservingProposalCreate.from_dict(observing_proposal_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



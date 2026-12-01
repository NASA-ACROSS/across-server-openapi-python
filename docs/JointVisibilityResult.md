# JointVisibilityResult

A Pydantic model class representing the joint visibility calculation parameters.  This class is used for joint visibility calculations in the ACROSS SSA system.  Parameters ---------- instrument_ids: list[UUID]     List of instrument IDs to check visibility against visibility_windows: list[VisibilityWindow]     List of joint visibility windows for all the instruments observatory_visibility_windows: dict[UUID, list[VisibilityWindow]]     Dictionary mapping instrument IDs to their respective visibility windows warnings: str     Optional warnings regarding the joint visibility calculation results

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrument_ids** | **List[UUID]** |  | 
**visibility_windows** | [**List[VisibilityWindow]**](VisibilityWindow.md) |  | 
**observatory_visibility_windows** | **Dict[str, List[VisibilityWindow]]** |  | 
**warnings** | **str** | Optional warnings regarding the joint visibility calculation results | [optional] [default to 'These visibility windows are calculated based on publicly available ephemerides and observatory constraints. As a result, they are rough estimates and will not perfectly reflect the target visibility for each observatory. For detailed visibility windows, we recommend visiting the observatory website or requesting information from the individual science teams.']

## Example

```python
from across.sdk.v1.models.joint_visibility_result import JointVisibilityResult

# TODO update the JSON string below
json = "{}"
# create an instance of JointVisibilityResult from a JSON string
joint_visibility_result_instance = JointVisibilityResult.from_json(json)
# print the JSON string representation of the object
print(JointVisibilityResult.to_json())

# convert the object into a dict
joint_visibility_result_dict = joint_visibility_result_instance.to_dict()
# create an instance of JointVisibilityResult from a dict
joint_visibility_result_from_dict = JointVisibilityResult.from_dict(joint_visibility_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# ProperMotion

Proper motion describes the apparent motion of a celestial object across the sky. It is represented by right ascension (RA) and declination (Dec), along with an epoch, indicating the reference time for the measurements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ra** | **float** | Component of proper motion in right ascension (RA). | 
**dec** | **float** | Component of proper motion in declination (dec). | 
**epoch** | **str** | Epoch of the proper motion measurement, e.g., &#39;J2000&#39;. | 

## Example

```python
from across.sdk.v1.models.proper_motion import ProperMotion

# TODO update the JSON string below
json = "{}"
# create an instance of ProperMotion from a JSON string
proper_motion_instance = ProperMotion.from_json(json)
# print the JSON string representation of the object
print(ProperMotion.to_json())

# convert the object into a dict
proper_motion_dict = proper_motion_instance.to_dict()
# create an instance of ProperMotion from a dict
proper_motion_from_dict = ProperMotion.from_dict(proper_motion_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



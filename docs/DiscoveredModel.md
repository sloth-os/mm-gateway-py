# DiscoveredModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**modalities** | **List[str]** |  | [optional] 

## Example

```python
from mmgateway.models.discovered_model import DiscoveredModel

# TODO update the JSON string below
json = "{}"
# create an instance of DiscoveredModel from a JSON string
discovered_model_instance = DiscoveredModel.from_json(json)
# print the JSON string representation of the object
print(DiscoveredModel.to_json())

# convert the object into a dict
discovered_model_dict = discovered_model_instance.to_dict()
# create an instance of DiscoveredModel from a dict
discovered_model_from_dict = DiscoveredModel.from_dict(discovered_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



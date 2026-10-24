# BackendModelDiscovery


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[DiscoveredModel]**](DiscoveredModel.md) |  | 

## Example

```python
from mmgateway.models.backend_model_discovery import BackendModelDiscovery

# TODO update the JSON string below
json = "{}"
# create an instance of BackendModelDiscovery from a JSON string
backend_model_discovery_instance = BackendModelDiscovery.from_json(json)
# print the JSON string representation of the object
print(BackendModelDiscovery.to_json())

# convert the object into a dict
backend_model_discovery_dict = backend_model_discovery_instance.to_dict()
# create an instance of BackendModelDiscovery from a dict
backend_model_discovery_from_dict = BackendModelDiscovery.from_dict(backend_model_discovery_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PluginDiscoveryError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | **str** |  | 
**path** | **str** |  | 

## Example

```python
from mmgateway.models.plugin_discovery_error import PluginDiscoveryError

# TODO update the JSON string below
json = "{}"
# create an instance of PluginDiscoveryError from a JSON string
plugin_discovery_error_instance = PluginDiscoveryError.from_json(json)
# print the JSON string representation of the object
print(PluginDiscoveryError.to_json())

# convert the object into a dict
plugin_discovery_error_dict = plugin_discovery_error_instance.to_dict()
# create an instance of PluginDiscoveryError from a dict
plugin_discovery_error_from_dict = PluginDiscoveryError.from_dict(plugin_discovery_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



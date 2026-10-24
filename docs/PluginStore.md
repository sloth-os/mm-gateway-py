# PluginStore


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[PluginEntry]**](PluginEntry.md) |  | 
**directory** | **str** |  | 
**errors** | [**List[PluginDiscoveryError]**](PluginDiscoveryError.md) |  | 
**persistent** | **bool** |  | 
**revision** | **str** |  | 
**watching** | **bool** |  | 

## Example

```python
from mmgateway.models.plugin_store import PluginStore

# TODO update the JSON string below
json = "{}"
# create an instance of PluginStore from a JSON string
plugin_store_instance = PluginStore.from_json(json)
# print the JSON string representation of the object
print(PluginStore.to_json())

# convert the object into a dict
plugin_store_dict = plugin_store_instance.to_dict()
# create an instance of PluginStore from a dict
plugin_store_from_dict = PluginStore.from_dict(plugin_store_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



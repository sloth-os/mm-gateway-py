# PluginSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commit** | **str** |  | [optional] 
**kind** | **str** |  | 
**path** | **str** |  | [optional] [default to '']
**ref** | **str** |  | [optional] 
**repository** | **str** |  | [optional] 
**subdirectory** | **str** |  | [optional] [default to '']

## Example

```python
from mmgateway.models.plugin_source import PluginSource

# TODO update the JSON string below
json = "{}"
# create an instance of PluginSource from a JSON string
plugin_source_instance = PluginSource.from_json(json)
# print the JSON string representation of the object
print(PluginSource.to_json())

# convert the object into a dict
plugin_source_dict = plugin_source_instance.to_dict()
# create an instance of PluginSource from a dict
plugin_source_from_dict = PluginSource.from_dict(plugin_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



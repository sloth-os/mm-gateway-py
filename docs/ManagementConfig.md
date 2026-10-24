# ManagementConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backends** | [**List[ManagedBackend]**](ManagedBackend.md) |  | [optional] 
**budget_allow_unpriced** | **bool** |  | [optional] [default to False]
**catalog_models** | **Dict[str, object]** |  | [optional] 
**keys** | [**List[ManagedKey]**](ManagedKey.md) |  | [optional] 
**outbound_proxy** | **str** |  | [optional] 
**proxies** | [**List[ManagedProxy]**](ManagedProxy.md) |  | [optional] 
**routing_default_optimize** | **str** |  | [optional] [default to 'balanced']
**routing_profiles** | [**Dict[str, ManagedRoutingProfile]**](ManagedRoutingProfile.md) |  | [optional] 

## Example

```python
from mmgateway.models.management_config import ManagementConfig

# TODO update the JSON string below
json = "{}"
# create an instance of ManagementConfig from a JSON string
management_config_instance = ManagementConfig.from_json(json)
# print the JSON string representation of the object
print(ManagementConfig.to_json())

# convert the object into a dict
management_config_dict = management_config_instance.to_dict()
# create an instance of ManagementConfig from a dict
management_config_from_dict = ManagementConfig.from_dict(management_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



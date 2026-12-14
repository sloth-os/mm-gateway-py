# VoiceParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** |  | [optional] 
**language** | **str** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**name** | **str** |  | 
**normalize_volume** | **bool** | Level the sample&#39;s loudness before cloning. | [optional] 
**preview_text** | **str** | Text the new voice reads once, returned as the voice&#39;s &#x60;preview&#x60; (billed as speech). | [optional] 
**remove_background_noise** | **bool** |  | [optional] 

## Example

```python
from mmgateway.models.voice_parameters import VoiceParameters

# TODO update the JSON string below
json = "{}"
# create an instance of VoiceParameters from a JSON string
voice_parameters_instance = VoiceParameters.from_json(json)
# print the JSON string representation of the object
print(VoiceParameters.to_json())

# convert the object into a dict
voice_parameters_dict = voice_parameters_instance.to_dict()
# create an instance of VoiceParameters from a dict
voice_parameters_from_dict = VoiceParameters.from_dict(voice_parameters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



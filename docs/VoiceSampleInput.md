# VoiceSampleInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**role** | **str** | &#x60;sample&#x60;: a recording of the speaker to clone. &#x60;prompt&#x60;: one short extra clip of the same speaker, with its &#x60;transcript&#x60;, that steers similarity and stability (MiniMax: under 8 s). | [optional] [default to 'sample']
**transcript** | **str** | What the clip says. On a &#x60;sample&#x60;, providers that check it (MiniMax: up to 200 characters) reject a recording whose speech does not match; a &#x60;prompt&#x60; clip requires it. | [optional] 
**type** | **str** |  | 
**uri** | **str** | Absolute media URI. Inline media uses a base64 data URI. | 

## Example

```python
from mmgateway.models.voice_sample_input import VoiceSampleInput

# TODO update the JSON string below
json = "{}"
# create an instance of VoiceSampleInput from a JSON string
voice_sample_input_instance = VoiceSampleInput.from_json(json)
# print the JSON string representation of the object
print(VoiceSampleInput.to_json())

# convert the object into a dict
voice_sample_input_dict = voice_sample_input_instance.to_dict()
# create an instance of VoiceSampleInput from a dict
voice_sample_input_from_dict = VoiceSampleInput.from_dict(voice_sample_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



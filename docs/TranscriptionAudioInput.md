# TranscriptionAudioInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_seconds** | **float** | The recording&#39;s length in seconds, when known. The gateway measures inline WAV, MP3, FLAC, Ogg and MP4/M4A recordings itself. The length rules out models whose limit it exceeds and prices the estimate; the provider&#39;s reported length settles the cost. | [optional] 
**type** | **str** |  | 
**uri** | **str** | The recording: an HTTP(S) URL, or a base64 audio (or video) data URI of up to 100 MiB. | 

## Example

```python
from mmgateway.models.transcription_audio_input import TranscriptionAudioInput

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptionAudioInput from a JSON string
transcription_audio_input_instance = TranscriptionAudioInput.from_json(json)
# print the JSON string representation of the object
print(TranscriptionAudioInput.to_json())

# convert the object into a dict
transcription_audio_input_dict = transcription_audio_input_instance.to_dict()
# create an instance of TranscriptionAudioInput from a dict
transcription_audio_input_from_dict = TranscriptionAudioInput.from_dict(transcription_audio_input_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# Speech Recognition API
## gvoice.InitRecognition(culture, choices)
Initialize the speech recognition engine. *Can be called multiple times (this will stop all recognitions).*

### Arguments
- culture (optional): The culture to use. Use the format "fr-FR".
- choices (optional): Specific grammar to analyse.

### Returns
- culture: The culture to use. Defaults to argument `culture`. May change if the specified culture is not supported, in that case it will fallback to the default computer culture.

### Example
`gvoice.InitRecognition("fr-FR", { "Bonjour", "ça va ?" })`

## gvoice.StopRecognition()
Start recognition

`gvoice.StartRecognition()`

## gvoice.StopRecognition()
Stop recognition

`gvoice.StopRecognition()`

## gvoice.FlushRecognitionQueue() **[INTERNAL]**
Flush the speech recognition queue, this will trigger all pending OnSpeechRecognized hooks.
**This is already managed by the Lua layer.**

# Text to Speech API
## gvoice.Speak(text)
Speak the specified text
### Arguments
- text: Text to speak
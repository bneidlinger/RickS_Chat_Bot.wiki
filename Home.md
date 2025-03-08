# Voice Synthesis Feature

The Rick chatbot now includes voice synthesis capabilities, allowing Rick to actually speak his responses! This adds a whole new dimension to the chatbot experience.

## Features

- 🔊 **Text-to-Speech Conversion**: Rick's text responses are converted to speech
- 🧪 **Rick Voice Characteristics**: Speech includes Rick's distinctive vocal traits
- 🌍 **Fully Offline Capable**: No API keys or internet connection required after setup
- ⚡ **Background Processing**: Long responses are processed asynchronously
- 🎛️ **Voice Controls**: Toggle voice on/off and mute audio

## Setup Instructions

1. **Install Voice Dependencies**:
   ```
   python setup_voice.py
   ```
   This script will:
   - Install required Python packages
   - Download a suitable TTS model
   - Run a test to verify the setup

2. **Alternative Setup Method**:
   ```
   pip install -r requirements.txt
   python -c "from TTS.api import TTS; TTS('tts_models/en/vctk/vits')"
   ```

3. **Configuration**:
   Voice settings can be configured in `rick_config.py`. Key settings include:
   - Enable/disable voice synthesis
   - Select a specific TTS model
   - Adjust voice characteristics (speed, pitch, energy)
   - Configure burp sound effects

## Usage

Once set up, the voice feature works automatically:

1. Rick's responses will be converted to speech and played
2. Click the 🔊 button next to any message to replay the audio
3. Use the Voice toggle to enable/disable voice synthesis
4. Use the Mute button to temporarily silence audio

## Voice Customization

You can adjust Rick's voice characteristics in `rick_config.py`:

```python
CONFIG["voice"] = {
    "enabled": True,  
    "characteristics": {
        "speed": 1.15,  # Speed factor (higher = faster)
        "pitch": 2.0,   # Pitch adjustment (higher = higher pitch)
        "energy": 1.2,  # Volume/energy factor
        "burp_probability": 0.3  # Probability of adding burp sounds
    }
}
```

## Advanced: Training a Custom Rick Voice

For the most authentic experience, you can train a custom Rick voice model:

1. **Collect Voice Samples**:
   - Extract clean audio clips of Rick from the show
   - Cut into sentence-length segments (5-10 minutes total)
   - Create a transcript for each segment

2. **Prepare Dataset**:
   - Organize audio and transcripts following TTS conventions
   - See the [[Coqui TTS documentation](https://github.com/coqui-ai/TTS)](https://github.com/coqui-ai/TTS) for details

3. **Train Model**:
   - Use the TTS CLI or Python API to train a custom voice model
   - Update the `custom_model_path` in `rick_config.py`

## Limitations

- Initial voice synthesis is resource-intensive during first run
- Voice may not perfectly match Rick's from the show
- Burp sound effects must be manually added to sound files

## Future Improvements

- [ ] Integrated burp sound effects
- [ ] Voice emotion detection for different speech patterns
- [ ] Pre-trained Rick voice model
- [ ] Audio caching for improved performance
- [ ] Drunk voice mode that gets worse over a session
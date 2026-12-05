# apps-audio

Experiments with audio processing and music generation using different approaches.

## Experiments

### Diffusion Models (`diffusion_audio.py`)

Experiments with diffusion models for audio generation.

* First tried training models directly on raw audio signals, but the models struggled to learn meaningful patterns.
* Then explored continuous latent representations using EnCodec; however, these experiments also did not produce satisfactory results.
* The current model is not working yet, but I plan to improve it in the future.

### Transformer Models (`transformer_audio.py`)

Experiments with Transformer-based audio generation using discrete VQ tokens produced by EnCodec.

* Trained on short audio samples (2 and 10 seconds) of musical instruments.
* The approach showed some initial progress, but the generated audio quality was not satisfactory. Further work is needed.

## Shared Utilities

### `audio_utils.py`

Provides reusable audio utilities for dataset handling, preprocessing, model management, audio visualization, and loss calculation.

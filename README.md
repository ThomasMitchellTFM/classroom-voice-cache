# Classroom Voice Cache

Reuse ElevenLabs recordings across Fact Drop and Knowledge Run with a private S3 bucket. Each clip includes MP3 audio and word timings. Classroom playback stays offline.

[Setup, permissions and troubleshooting](docs/voice-cache.md)

## Try a lookup without generating speech

Use Python 3.10+ with an AWS profile that can read your bucket. Set `AWS_DEFAULT_REGION` and `VOICE_BUCKET` in your shell.

```bash
python -m pip install -r requirements.txt
python - <<'PY'
import os
from pathlib import Path
from tools import voice_cache

cache = voice_cache.connect(os.environ["VOICE_BUCKET"])
clip = cache.resolve(Path("cache"), "JBFqnCBsd6RMkjVDRZzb", "Hello world", dry=True)
print("Hit" if clip else "Miss")
PY
```

A dry lookup writes nothing and needs no ElevenLabs key. Without `dry=True`, existing local recordings can be uploaded and S3 hits saved locally. A miss returns `None` unless the caller explicitly supplies a generation callback. Check the user's budget or confirmation before passing that callback.

## Development

This repository maintains the shared helper. The game-specific commands in the guide run in the respective S3-enabled game checkouts. Copy `tools/voice_cache.py` and its contract tests together when updating those projects.

Run `python -m unittest discover -s tests -v` without credentials or dependencies. Tests simulate S3 and ElevenLabs. Keep recordings, credentials and deployment-specific configuration private.

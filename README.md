# Dettato — unofficial Pinokio launcher

![Project preview](docs/project-preview.webp)

Actual local form with a synthetic example tone selected; inference not run.

Local audio-to-MIDI web UI for [KobiMusic Dettato](https://github.com/kobimusic/dettato).

1. In Pinokio, **Download from URL**: https://github.com/ChrisTorng/dettato.pinokio
2. Select **Install → Start → Open Web UI**.
3. Upload audio (WAV, FLAC, MP3, etc.) and download performance MIDI, JSON summary or ZIP.

Windows x64 / NVIDIA or Ubuntu x64; CPU fallback is slower. Requires Pinokio AI bundle (uv, Git, Python 3.12 provisioning), FFmpeg for unsupported compressed formats. Weights download on first use. The service is loopback-only at port 50881. Outputs are in `app/runs`; Update preserves previous jobs. Use View log if processing fails.

Performance timing is retained, not quantized notation; instruments and velocity require review. Physical GPU inference remains to be verified.

[Models](https://huggingface.co/collections/kobimusic/dettato) · [MIT License](LICENSE) for original launcher only; upstream code, models and dependencies retain their own terms.

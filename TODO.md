# TODO: Evaluate AmaFloat integration for ComfyUI

- [ ] Evaluate [AmaFloat](https://github.com/AmaLS367/AmaFloat) (`amafloat-torch`) in a disposable ComfyUI environment. Pin an audited release or commit and verify its checksum; avoid running an unpinned remote installer in the primary environment.
- [ ] On a 4 GB NVIDIA GPU, record driver, PyTorch/CUDA, ComfyUI and AmaFloat versions. Compare identical checkpoints, seeds, samplers, resolutions and workflows against the BF16 baseline and existing native quantization/offload options. Measure cold-load time, peak and steady VRAM, CPU RAM, sampling time, and latent/output equality.
- [ ] Reproduce the published Wan2.1 1.3B or SANA 600M case, then test complete real workflows (including text encoders, VAE, LoRAs and target SDXL/FLUX models). The published Wan result uses synthetic conditioning; it does not guarantee end-to-end savings.
- [ ] Verify integration with ComfyUI's native asynchronous weight streaming and model management: model switching, offload/onload, cancellation, LoRA changes, and the low-VRAM budget. Retain existing fallbacks for unsupported dtypes, quantization formats or compilation paths.
- [ ] Evaluate whether an optional custom node or native integration is the better boundary. Only propose upstream integration after reproducible correctness and end-to-end benefits; keep the existing model loading and quantization behavior as the default fallback.

References:
- [AmaFloat diffusion and ComfyUI documentation](https://github.com/AmaLS367/AmaFloat/blob/bd0c2318da2ba9f039daf2ba25cd9c7b47fab516/docs/diffusion.md)
- [ComfyUI quantization documentation](https://github.com/Comfy-Org/ComfyUI/blob/3640a9fa3db75e9cfc47a5f6f80e20f0ed6008ed/QUANTIZATION.md)

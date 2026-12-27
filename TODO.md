# TODO: Evaluate AmaFloat integration for ComfyUI

- [ ] Evaluate [AmaFloat](https://github.com/AmaLS367/AmaFloat) (`amafloat-torch`) in a disposable ComfyUI environment. Pin an audited release or commit and verify its checksum; avoid running an unpinned remote installer in the primary environment.
- [ ] On a 4 GB NVIDIA GPU, record driver, PyTorch/CUDA, ComfyUI and AmaFloat versions. Compare identical checkpoints, seeds, samplers, resolutions and workflows against the BF16 baseline and existing native quantization/offload options. Measure cold-load time, peak and steady VRAM, CPU RAM, sampling time, and latent/output equality.
- [ ] Reproduce the published Wan2.1 1.3B or SANA 600M case, then test complete real workflows (including text encoders, VAE, LoRAs and target SDXL/FLUX models). The published Wan result uses synthetic conditioning; it does not guarantee end-to-end savings.
- [ ] Verify integration with ComfyUI's native asynchronous weight streaming and model management: model switching, offload/onload, cancellation, LoRA changes, and the low-VRAM budget. Retain existing fallbacks for unsupported dtypes, quantization formats or compilation paths.
- [ ] Evaluate whether an optional custom node or native integration is the better boundary. Only propose upstream integration after reproducible correctness and end-to-end benefits; keep the existing model loading and quantization behavior as the default fallback.

## Reproducible benchmark notes

- [ ] Record the AmaFloat node source commit and the wheel version, build source commit and SHA-256 separately. Use a complete audited checkout and its local `comfyui/install.py --comfyui /path/to/disposable/ComfyUI --python /path/to/its/python --wheel /path/to/verified.whl`. A pinned URL for the piped installer alone does not pin node files: it may still download from master, and the normal requirements allow any `amafloat-torch>=0.3.0`. Verify the installed version and copied node files. If using a released wheel, verify that its tagged source contains the changes being measured (the 0.3.0 wheel predates weight-placement optimization #40). Do not modify the primary ComfyUI environment.
- [ ] Keep default dynamic VRAM and legacy patcher measurements separate. For Wan, use identical patcher options on each A/B pair; the documented legacy comparison uses `--disable-dynamic-vram --bf16-unet`. Record checkpoint storage/compute dtype, CPU offload and patcher settings. Compare latent hashes within the same profile, not across different patchers.
- [ ] As a smaller FP16 control, test SD 1.5 with identical seeds and record peak VRAM, latency and output equality. Treat upstream benchmark numbers as reference, not results for this machine. The larger Qwen expert-cache benchmark is not evidence for a 4 GB diffusion workload.

References:
- [AmaFloat diffusion and ComfyUI documentation](https://github.com/AmaLS367/AmaFloat/blob/bd0c2318da2ba9f039daf2ba25cd9c7b47fab516/docs/diffusion.md)
- [AmaFloat installer (audited source)](https://github.com/AmaLS367/AmaFloat/blob/1811f60dba92783067774fa6d7d8aed7f92fe7f1/comfyui/install.py)
- [AmaFloat updated diffusion benchmark](https://github.com/AmaLS367/AmaFloat/blob/1811f60dba92783067774fa6d7d8aed7f92fe7f1/docs/diffusion.md#wan21-13b-in-comfyui)
- [ComfyUI quantization documentation](https://github.com/Comfy-Org/ComfyUI/blob/3640a9fa3db75e9cfc47a5f6f80e20f0ed6008ed/QUANTIZATION.md)

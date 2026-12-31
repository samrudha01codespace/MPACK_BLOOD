# MPACK_Blood

Tensor-aware AI model compression, static capability inspection, and `.mp` archive CLI written in **Blood**.

## Features
- **Static Capability Inspector (`inspect`)**: Inspects **GGUF**, **MNN**, **LiteRT-LM** (`tf_lite_vision_encoder`), and **MediaPipe `.task`** packages without loading model weights or initializing inference.
- **Tensor-Aware Compression (`pack` / `unpack` / `list`)**:
  - `Split16`: Separates exponent/high bytes from mantissa/low bytes + Zstd.
  - `BitPlane4`: 4-bit nibble bit-plane decomposition + Zstd.
  - **Bit-Exact Guardrails**: Automatically preserves `.task`, `.litertlm`, `.mnn`, `.mtok`, `.json`, `.txt`, and companion files 100% bit-exact losslessly.

## Quickstart
```bash
# Check, test, and build
blood check
blood test
blood build

# Inspect a model's capabilities statically (JSON output)
./mpack_blood inspect /path/to/model_or_dir

# Pack, list, and unpack
./mpack_blood pack /path/to/model.gguf model.mp
./mpack_blood list model.mp
./mpack_blood unpack model.mp restored.gguf
```

## License
MIT

# 🖥️ local-llm-setup

Personal setup for running LLMs locally with llama.cpp + Vulkan (RADV) for tests via Docker.

**Hardware:** MSI AMD Radeon RX 5500 XT 8GB Mech OC (gfx1010) · Intel i5-9400F · 16GB RAM  
**OS:** Ubuntu 24.04 LTS

---

## Why Vulkan instead of ROCm?

The RX 5500 XT (gfx1010) has a known regression since ROCm 5.3 where `hipMalloc` returns 47-bit addresses that exceed the GPU's physical memory aperture, causing a hard crash during model load. Vulkan + RADV sidesteps the issue entirely.

See [llama.cpp #20564](https://github.com/ggml-org/llama.cpp/issues/20564) for the full diagnosis.

---

## Prerequisites

- [Docker](https://docs.docker.com/engine/install/ubuntu/) + [Docker Compose](https://docs.docker.com/compose/install/)
- AMDGPU + RADV driver loaded on the host (`vulkaninfo` should list your GPU)

---

## Structure

```
.
├── docker-compose.yml
├── models/          # drop your .gguf files here
└── README.md
```

---

## docker-compose.yml

```yaml
services:
  llama-server:
    image: ghcr.io/ggml-org/llama.cpp:server-vulkan
    devices:
      - /dev/dri
    group_add:
      - video
      - render
    volumes:
      - ./models:/models
    ports:
      - "8080:8080"
    command: >
      -m /models/your-model.gguf
      --host 0.0.0.0
      --port 8080
      -ngl 99
```

---

## Usage

```bash
# Drop a .gguf model into ./models/

docker compose up
```

API available at `http://localhost:8080`.

Quick test:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "hello!"}]
  }'
```

---

## Tested models

| Model | Quant | Status |
|-------|-------|--------|
| llama3.2:1b | Q8_0 | ✅ GPU via Vulkan |

---

llama-server working with Vulkan — 126 t/s on RX 5500 XT
llama-server with Vulkan backend is fully working via REST API (OpenAI-compatible):
ggml_vulkan: 0 = Radeon RX 5500 XT (RADV NAVI14) (radv) | fp16: 1
load_tensors: offloaded 17/17 layers to GPU
Vulkan0 model buffer size = 1252.41 MiB
main: server is listening on http://0.0.0.0:8080
Performance:

llama-cli Vulkan: 66 t/s generation
llama-server Vulkan API: 126 t/s (predicted_per_second: 126.17)
CPU baseline: ~20 t/s

Complete workaround for gfx1010:
Install Vulkan 

sudo apt install -y vulkan-tools libvulkan-dev glslc spirv-tools

# Build llama.cpp with Vulkan
cmake -B build -DGGML_VULKAN=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)

# Run server (no ROCm flags needed)
./build/bin/llama-server --model <model> --n-gpu-layers 99 --host 0.0.0.0 --port 8080
No ROCm, no HIP, no HSA flags. Just Mesa RADV. Works on Ubuntu 24.04 + kernel 6.17.

*Work in progress. PRs and suggestions welcome.*

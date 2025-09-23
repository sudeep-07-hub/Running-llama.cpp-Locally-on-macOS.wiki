# Running llama.cpp Locally on macOS

This document walks through installing prerequisites, setting up llama.cpp via Homebrew, downloading a quantized model, and interacting with it from Python.

## Prerequisites :
* **Operating System**: macOS or Linux (works best on Apple Silicon for Metal acceleration).
* **Python**: ≥ 3.9 (recommended 3.10+).
* **Homebrew**: Required for macOS (to install dependencies like cmake).

## 1. Install Homebrew ( if not installed ) :

Check if home-brew is already installed :

    brew --version

If not :

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Verify installation : 
 
    brew --version

## 2. Install llama.cpp :

Use home-brew to install :

    brew install llama.cpp

This will install both the llama CLI and llama-sever binary.

Reference :

 [Homebrew Formulae]( https://formulae.brew.sh/formula/llama.cpp),
 [llama.cpp]( https://github.com/ggml-org/llama.cpp)

## 3. Run llama server with Hugging Face model :

llama-server supports loading models directly from Hugging Face without manual downloading. You just need to specify the repository and file name.

Example ([ mistralai/Mistral-7B-Instruct-v0.3 ](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3) ) :

    llama-sever \
    --hf-repo MaziyarPanahi/Mistral-7B-Instruct-v0.3-GGUF \
    --hf-file Mistral-7B-Instruct-v0.3.Q4_K_M.gguf \
    --host 0.0.0.0 \
    --port 8080 \
    --api-key <Your key> \
    -ngl -1 \
    -t 8 \
    -kvu

Flags explained :

`- -hf-repo —> Hugging face repo containing GGUF models.`
`- -hf-file —> Specific quantized model file to use ( e.g. Q4_K_M)`
`- -host —> Bind server ( use 0.0.0.0 for all interfaces).`
`- -port —> API server port.`
`- -api-key —> For authentication.`
`-ngl —> GPU layers to offload (-1 = auto for Metal on Mac).`

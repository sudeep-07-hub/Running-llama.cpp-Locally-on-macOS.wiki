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

 [Homebrew Formulae](url),
 [llama.cpp](url)

## 3. Run llama server with Hugging Face model :

llama-server supports loading models directly from Hugging Face without manual downloading. You just need to specify the repository and file name.

Example ( mistralai/Mistral-7B-Instruct-v0.3 [HF](url) ) :








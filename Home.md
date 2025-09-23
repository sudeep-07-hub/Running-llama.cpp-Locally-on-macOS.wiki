# Fine-Tuning LLM with mlx_lm

This document walks through how to fine-tune a llm using mlx_lm framework, and how to convert the resulting fine-tuned models into GGUF format for use with llama.cpp.

1. Install mlx_lm :

If not already installed :

    pip install mlx_lm

**Note** : Requires Python 3.10+ and macOS with Apple Silicon ( M1/M2/M3).

2. Convert Hugging Face model to MLX format :

You can start with a Hugging Face transformer model and convert it to MLX for training. Quantization helps save VRAM during fine-tuning.

     mlx_lm.convert —hf-path < Hugging Face Model path > -q

Flags explained :

`- -hf-path —> Path to the Hugging Face model`

`-q —> Generate a quantized model.`

This produces a quantized mlx_model ready for fine-tuning.

3. Prepare the Dataset :

Organize your dataset into training, validation (optional), and test (optional) splits. For fine-tuning, only train and validation are required. Or use open source dataset from [Hugging Face](https://huggingface.co/datasets)

4. Fine-tune with LoRA : 

Run LoRA fine-tuning with mlx_lm.lora

    mlx_lm.lora \
  	--model ./mlx_model \
    --train \
  	--data ./data \
  	--fine-tune-type lora \
  	--optimizer adamw \
  	--batch-size 8 \
  	--iters 600 \
    --learning-rate 5e-05 \
  	--val-batches -1 \
  	--steps-per-report 10 \
    --steps-per-eval 100 \
  	--save-every 100 \
  	--mask-prompt \
  	--grad-checkpoint \
  	--max-seq-length 1024 \
  	--seed 42

Flags explained :

`--model —> Path (or Hugging Face repo) of the base model you want to fine-tune.`

`--train —> Enables training mode. Without this, the script may only load/evaluate the model.`

`--data —> Directory (or Hugging Face dataset) containing train.jsonl, valid.jsonl, and optionally.`

`--fine-tune-type —> Chooses the fine-tuning strategy. Options are:`

 `— lora : parameter efficient`

 `— dora : a bit more expressive than LoRA.`

 `— full : update all model weights.`

`--optimizer —> Optimization algorithm, adamw is widely used for transformers (better weight decay handling).`

`--batch-size —> Number of samples per step.`

`--iters —> Number of training iterations (steps).`

`--learning-rate —> Step size for updating model weights.`

`--val-batches —> Number of validation batches, -1 uses the entire validation set.`

`--steps-per-report —> Frequency (in steps) for printing training loss/logs to console.`

`--steps-per-eval —> Frequency for running validation (on the valid.jsonl set).`

`--save-every —> Save checkpoints every N steps.`

`--mask-prompt —> Mask the prompt in the loss when training.`

`--grad-checkpoint —> Activates gradient checkpointing.`

`--max-seq-length —> Maximum number of tokens per input sequence.`

`--seed —> The PRNG seed.`

This produces an ./adapters/ directory containing the LoRA weights.

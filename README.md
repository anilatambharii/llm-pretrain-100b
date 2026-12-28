# llm-pretrain-100b

A design outline for an LLM pretraining setup built on Megatron-LM, DeepSpeed and PyTorch FSDP.

## Status

This repository holds the plan only. No training code, scripts or configs are published here yet, and nothing in it has been run or tested at any scale. Treat it as notes, not a framework.

## What the plan covers

- A local simulation mode with a tiny GPT, so the pipeline can be checked on one machine before any cluster run
- Distributed training with Megatron-LM, DeepSpeed and PyTorch FSDP
- Tokenizer training with SentencePiece or Hugging Face tokenizers
- A streaming data pipeline for large datasets
- Launch scripts for Slurm, AWS and Docker
- Evaluation with perplexity and zero-shot tasks

## Planned layout

```
distributed_training/   DeepSpeed, Megatron-LM and FSDP integration
tokenizers/             SentencePiece and Hugging Face support
data_pipeline/          streaming dataset handling
cloud_configs/          AWS, Azure and GCP launch configs
parallelism/            hybrid parallelism settings
evaluation/             perplexity and zero-shot evaluation
scripts/                prepare_dataset.sh, train_local.sh, train_slurm.sh
```

## License

See [LICENSE](LICENSE).

# Harbor Benchmark Adapters

[December 2026 parity evidence](https://github.com/stein-wang0226/harbor-benchmark-adapters-source/tree/parity-20261219) · [GSM8K, 1,319 pairs](src/gsm8k/REPRODUCE.md) · [MMLU, 1,710 pairs](src/mmlu/REPRODUCE.md). The earlier release tags retain the original datasets and reports.

## GSM8K

GSM8K v0.2.0 converts all 7,473 train and 1,319 test examples from the pinned OpenAI release to native Harbor tasks. Both splits include a source manifest and a Harbor Registry dataset manifest. [Download the v0.2.0 archives and acceptance results](https://huggingface.co/datasets/steinwang/gsm8k-harbor/tree/v0.2.0) · [24-task v0.1.0 preview](https://github.com/stein-wang0226/harbor-benchmark-adapters-source/releases/tag/v0.1.0)

### Rebuild

```bash
uv sync --locked --package harbor-gsm8k-adapter --python 3.12
uv run --package harbor-gsm8k-adapter gsm8k --output-dir datasets/gsm8k-test
uv run --package harbor-gsm8k-adapter gsm8k --split train --output-dir datasets/gsm8k-train
```

The adapter can also use local copies of the pinned upstream files through `--source`. Read the [adapter guide](src/gsm8k/README.md) for task selection and Oracle commands.

### Acceptance

The control runner checks Oracle and wrong-answer submissions on each task plus three format controls per split. It compares the transferred answer bytes and verifier reward with the pinned upstream scorer. It records valid zero scores separately from infrastructure failures.

`python -m gsm8k.validation plan --help` describes the input and output layout for the validation plan. Each plan fixes the task digest and expected submission for every control. `python -m gsm8k.validation run --help` and `python -m gsm8k.validation audit --help` describe native execution and readback.

## English MMLU

`mmlu-v0.1.0` packages 14,042 English MMLU test questions across 57 subjects for Harbor 0.27.0. All 14,042 tasks passed the native Oracle. The release includes the frozen task archive, manifests, verifier evidence, and preliminary matched-generation results. [GitHub Release](https://github.com/stein-wang0226/harbor-benchmark-adapters-source/releases/tag/mmlu-v0.1.0) · [Hugging Face data](https://huggingface.co/datasets/steinwang/mmlu-harbor/tree/mmlu-v0.1.0) · [Source and reproduction](src/mmlu/README.md)

## Licensing

The adapter and task code use the [MIT License](LICENSE). The original GSM8K material retains its [OpenAI MIT notice](src/gsm8k/src/gsm8k/LICENSE.openai).

The English MMLU test material retains the [upstream MIT notice](src/mmlu/LICENSE.mmlu).

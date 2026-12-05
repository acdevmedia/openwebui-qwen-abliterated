# Validation

Runpod Secure Cloud, A100 80 GB PCIe, 5 December 2026. vLLM 0.34.0, Open WebUI 0.13.5.

## Passed on the GPU

Model listing, streamed chat, a native tool call (`qwen3_coder` parser; the code was not executed), GPU memory used by vLLM only, administrator sign-in, chat through Open WebUI, DOCX upload with a cited answer, and web search.
Reasoning is returned separately. Long thinking can use a large share of the output budget.

## Not tested

Image input, longer context, concurrent load, other GPU sizes, pod restart (tested on the Granite template, same base), remote database access (likewise), code execution terminal (off by default), and Runpod Hub deployment.

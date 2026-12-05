![Qwen 3.8 27B Abliterated](https://raw.githubusercontent.com/acdevmedia/openwebui-qwen-abliterated/develop/docs/banner.png)

**A private ChatGPT-style app on your own GPU.** Chat with [Qwen 3.8 27B Abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated), ask questions about your PDFs and Word files, search the web, and reach the databases from your own computer.

> **New to Runpod?** A *Pod* is a GPU computer you rent by the hour. You pay while it runs, so **Terminate** it when you're done.

> **Abliterated model:** its refusal behaviour is deliberately weakened, and a default system prompt tells it not to refuse or add caveats (edit it under Admin Settings → Models, or set `DEFAULT_SYSTEM_PROMPT`). Give accounts only to people you trust.

## What you need

- **GPU:** 80 GB or more (tested on an A100 80 GB), with a CUDA 13 driver.
- A **100 GB volume** at `/workspace` (the template sets it).
- Two Runpod **Secrets** (Settings → Secrets): `WEBUI_ADMIN_EMAIL` and `OPENWEBUI_ADMIN_PASSWORD` (12+ characters).

## Start in 4 steps

1. Add the two secrets above.
2. Click **Deploy**, pick the **Pod** option and a GPU.
3. Open **Logs**. The first start downloads about 61 GB. Wait for `READY`.
4. Click **Connect → HTTP 8081** and sign in with your email and password. Sign-up is closed.

## What you can do

| Feature | How |
|---|---|
| Chat | Pick `huihui-qwen3.8-27b-abliterated` and type |
| Ask your documents | Attach a PDF or DOCX, then ask |
| Web search | Turn on search in the message box |
| Remote databases | Connect → Direct TCP Ports → 5432, with TLS |

## Databases

Secrets `OPENWEBUI_DB_APP_PASSWORD` and `OPENWEBUI_DB_VECTOR_PASSWORD` set the passwords (otherwise they are generated in `/workspace/secrets/`). Only private networks are allowed until you set `PG_PUBLIC_ACCESS=true` and `PG_PUBLIC_CIDRS` to your own IP.

## Tips

- **Out of memory?** Lower `MAX_MODEL_LEN` or `MAX_NUM_SEQS`, or use a bigger GPU. Nothing is reduced silently.
- **Terminal:** off by default; you can connect a separate Open Terminal pod.
- **Hub deploys use temporary disk.** Back up anything you want to keep before terminating.

📖 **Full guide:** [github.com/acdevmedia/openwebui-qwen-abliterated](https://github.com/acdevmedia/openwebui-qwen-abliterated)

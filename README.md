![Qwen 3.8 Flash Abliterated API cover](cover.png)

# Qwen 3.8 Flash Abliterated API on HEX

Qwen 3.8 Flash Abliterated API on HEX with 512K context, image input, streaming and tool calls. OpenAI-compatible examples and OpenCode setup.

[Get a HEX key](https://hexapi.io/app/chat) · [API docs](https://hexapi.io/docs) · [Model pricing](https://hexapi.io/pricing) · [Telegram bot](https://t.me/hexapi_app)

## Quickstart

Send the exact model ID `qwen3.8-flash-abliterated` to the OpenAI-compatible Chat Completions endpoint. Set `HEX_API_KEY` in your shell before running the example.

```bash
curl --fail-with-body https://api.hexapi.io/v1/chat/completions \
  -H "Authorization: Bearer $HEX_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"model":"qwen3.8-flash-abliterated","messages":[{"role":"user","content":"Give three ways to improve form accessibility in a web app."}],"max_tokens":512}'
```

## Working with Qwen 3.8 Flash Abliterated

The context window is 511,993 tokens. HEX sets a maximum of 8,192 output tokens per request. Chat Completions supports image inputs, streaming, and function calls.

### Analyze an image

Save a PNG screenshot you own as `screenshot.png`, then run this with the OpenAI Python SDK installed.

```python
import base64
import os
from pathlib import Path
from openai import OpenAI

client = OpenAI(api_key=os.environ["HEX_API_KEY"], base_url="https://api.hexapi.io/v1")
png = base64.b64encode(Path("screenshot.png").read_bytes()).decode("ascii")
reply = client.chat.completions.create(
    model="qwen3.8-flash-abliterated",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "List three accessibility improvements for this UI."},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64," + png}},
    ]}],
    max_tokens=512,
)
print(reply.choices[0].message.content)
```

## OpenCode and model catalog

Refresh your HEX setup in the bot, then select **Qwen 3.8 Flash Abliterated** in OpenCode. See the [HEX OpenCode setup](https://github.com/hexapi-io/hex-opencode-setup) and the [Abliterated and uncensored AI model catalog](https://github.com/hexapi-io/hex-model-catalog) for related models.

HEX provides hosted API access. Use the model under the [HEX Terms](https://hexapi.io/terms).
